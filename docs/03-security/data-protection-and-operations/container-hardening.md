---
title: "Container and runtime hardening: non-root, read-only FS, minimal images"
phase: 03-security
section: data-protection-and-operations
status: learning
updated: 2026-12-20
---

## What it is

Runtime hardening limits what an attacker can do **after** they run code inside the service: through
a deserialization bug, an image-parsing library, a compromised dependency. It does not stop that first
step. It decides whether the next ones work: rewriting the service's code so the change survives a
worker restart, becoming root inside the container, changing files they do not own, exhausting the
host's memory or process table. [Threat modeling](../foundations/threat-modeling.md) ranks this for
the content service's image worker (row 4). Building small, reproducible images is
[Phase 8 — Image hygiene](../../08-infrastructure-and-delivery/image-hygiene.md).

Each restriction, with the attack it stopped in a container built for this topic (Docker 29.10.1,
Linux 7.0, `python:3.12-slim` and `node:24-alpine` bases):

| Restriction | Attack tried | Without it | With it |
|---|---|---|---|
| Non-root user that owns none of its code | append to `/app/app/main.py` and to FastAPI's `__init__.py` | (as root) both writes work | `Permission denied` for both |
| `--read-only` root filesystem | the same writes as root | both work | `Read-only file system` |
| `--cap-drop ALL` | root changes ownership of the app's code | `chown` works | `Operation not permitted` |
| `--cap-drop ALL` | root reads a `0400` file owned by uid 10001 | readable (`DAC_OVERRIDE`) | `Permission denied` |
| `--security-opt no-new-privileges` | uid 10001 runs a setuid-root copy of `cp` to overwrite root-owned code | euid 0, code overwritten, even with `--cap-drop ALL` | euid stays 10001, `Permission denied` |
| `--pids-limit 64` | start 500 sleeping child processes | all 500 started | 63 started, then `Resource temporarily unavailable` |
| `--memory 128m --memory-swap 128m` | allocate 64 MiB at a time | (unbounded) | killed after 64 MiB: exit 137, `OOMKilled=true` |

**Capabilities.** Root in a container is not full root: Docker kept 14 capabilities by default here
(`CapEff` `00000000a80425fb`: `CHOWN`, `DAC_OVERRIDE`, `FOWNER`, `FSETID`, `KILL`, `SETGID`, `SETUID`,
`SETPCAP`, `NET_BIND_SERVICE`, `NET_RAW`, `SYS_CHROOT`, `MKNOD`, `AUDIT_WRITE`, `SETFCAP`), the list in
Docker's run reference. A non-root process had none. `no-new-privileges` matters even with every
capability dropped, because a setuid-root binary still yields **euid 0**, and euid 0 owns root's files:
no capability is needed to write them. `python:3.12-slim` ships eight setuid-root binaries (`su`,
`mount`, `passwd` and others); `node:24-alpine` had none.

**Privileged ports are not a boundary here.** Docker set `net.ipv4.ip_unprivileged_port_start=0`
inside the container, so uid 10001 bound port 80 with no capability. With the sysctl at 1024, uid
10001 and root with `--cap-drop ALL` both got `Permission denied`; root with the default set bound it.

**Seccomp.** Every process showed `Seccomp: 2` (filter mode) under Docker's default profile, which
Docker's documentation describes as an allowlist that "disables around 44 system calls out of 300+",
and which allows `unshare --user` (docs-only: no syscall was tested against it).

**Dangers not run here.** Mounting `/var/run/docker.sock` into a container hands it the Docker API;
OWASP's Docker Security Cheat Sheet (Rule #1, read 2026-12-20): "Giving someone access to it is
equivalent to giving unrestricted root access to your host." And `--privileged` "will add ALL Linux
kernel capabilities to the container" (same cheat sheet, under Rule #3). Neither was run.

## Why it exists (what came before)

A service on a virtual machine ran as a dedicated Unix user under an init system that could drop
privileges, and hardening meant file permissions and `chroot`. Containers made a full root filesystem
per service the default, with `root` as the default user, and early images ran everything as root
because nothing failed. The kernel features underneath (capabilities, `no_new_privs`, seccomp,
cgroups) predate containers; Docker and Kubernetes exposed them as flags that a service now has to
ask for.

## Smallest example

The Python service. Dependencies are installed as root, into the system `site-packages`; the code is
copied in, owned by root; only then does the image switch to an unprivileged user. The base image is
pinned by digest:

```dockerfile
FROM python:3.12-slim@sha256:57cd7c3a7a273101a6485ba99423ee568157882804b1124b4dd04266317710de
RUN useradd --uid 10001 --no-create-home --shell /usr/sbin/nologin app
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app/ ./app/
USER 10001
ENV PYTHONDONTWRITEBYTECODE=1
EXPOSE 8000
CMD ["python", "-m", "uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

The Node service uses the base image's `node` user (uid 1000); `COPY` leaves the files owned by root:

```dockerfile
FROM node:24-alpine@sha256:0b019592717d952c939500c73f855a8441f7b6d0b9ad4b4cdcaf086c7de477c4
WORKDIR /app
COPY package.json server.js ./
USER node
EXPOSE 8080
CMD ["node", "server.js"]
```

Run with every restriction from the table (the memory figure is this service's, not a default):

```bash
docker run --read-only --tmpfs /tmp:size=64m \
  --cap-drop ALL --security-opt no-new-privileges \
  --pids-limit 64 --memory 256m --memory-swap 256m \
  -p 127.0.0.1:8000:8000 content-api
```

**What the services had to change for `--read-only`.** The Node service started and served unchanged,
both as `node server.js` and as `npm start` (npm 11.21.3). The Python service started and answered
`/health`, but its upload endpoint, which reads a multipart file through FastAPI's `UploadFile`, took
a 500 kB file and refused a 2 MB one with `400 {"detail":"There was an error parsing the body"}` and
nothing in the server log: the larger file is spooled to a temporary file, and there was nowhere to
write it. With `--tmpfs /tmp` the 2 MB upload returned 200. Docker mounted that tmpfs `rw,nosuid,nodev,
noexec`; `noexec` refused `/tmp/x.sh`, but `python /tmp/x.py` and `sh /tmp/x.sh` still ran, so it does
not stop an attacker who already has an interpreter.

**Minimal images.** Fewer packages are less to exploit and less to patch:

| Base | Shell | Packages | Setuid binaries |
|---|---|---|---|
| `python:3.12-slim` (Debian) | `sh`, `bash` | 87 (`dpkg-query`) | 8 |
| `node:24-alpine` | BusyBox `sh` | 19 (`apk info`) | 0 |
| `gcr.io/distroless/nodejs24-debian13:nonroot` | none | 28 entries in `/var/lib/dpkg/status.d` | 0 |

The cost is debugging. On the distroless image, which runs as uid 65532, `docker exec … sh` failed
with `executable file not found`. A second container sharing its PID namespace
(`--pid=container:<name>`) could list its processes; Kubernetes' ephemeral debug containers are the
same idea (docs-only).

The same restrictions as a Kubernetes container `securityContext` (docs-only: no cluster was used):

```yaml
securityContext:
  runAsNonRoot: true
  runAsUser: 10001
  readOnlyRootFilesystem: true
  allowPrivilegeEscalation: false   # the no_new_privs flag
  capabilities: { drop: ["ALL"] }
  seccompProfile: { type: RuntimeDefault }
resources: { limits: { memory: 256Mi } }
volumeMounts: [{ name: tmp, mountPath: /tmp }]   # volume: emptyDir with medium: Memory, sizeLimit: 64Mi
```

### Find the bug

A teammate's Python Dockerfile, reviewed on its own (the platform adds the runtime flags):

```dockerfile
FROM python:3.12-slim@sha256:57cd7c3a7a273101a6485ba99423ee568157882804b1124b4dd04266317710de
RUN useradd --uid 10001 --create-home --shell /usr/sbin/nologin app
WORKDIR /app
USER 10001
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app/ ./app/
ENV PYTHONDONTWRITEBYTECODE=1
EXPOSE 8000
CMD ["python", "-m", "uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

<details><summary>Answer</summary>

`USER 10001` comes before `pip install`, so the dependencies are installed as the runtime user. The
system `site-packages` is not writable by that user, and pip says so in the build log ("Defaulting to
user installation because normal site-packages is not writeable"), then installs into
`/home/app/.local/lib/python3.12/site-packages`, owned by uid 10001. The application code is still
root-owned (`COPY` ignores `USER`), so the image looks right at a glance; its dependencies are not.

`ATTACK`, as uid 10001 in the running container: appending a line to FastAPI's `__init__.py` that
writes a marker file worked, and the next Python process that imported the app ran it, which is what
the next worker restart would do. In the fixed image the same append failed with `Permission denied`.
Under `--read-only` both images refused the write, which is why the image should not rely on it: a
platform default, a debug run or a different orchestrator can drop the flag.

Fix: install as root, switch user last, as in the example above.

```dockerfile
RUN useradd --uid 10001 --no-create-home --shell /usr/sbin/nologin app
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app/ ./app/
USER 10001
```

</details>

## Tradeoffs & when it's wrong

**For hardening every service:** each flag is one line, the table shows each one stopping a concrete
next step, and they cost nothing at runtime once the service starts. Defence in depth with layers that
fail independently ([Security principles](../foundations/security-principles.md)): a non-root user
protects the code when someone drops `--read-only`, and `--read-only` protects it when an image gets
ownership wrong. **Against:** each one breaks something until it is accounted for (the silent upload
failure above), limits need tuning per service (a memory limit too low is an outage), and minimal
images trade attack surface for debuggability.

**What it does not stop.** Anything the service's own credentials allow: an attacker in the process
can query the database and call Vault as the service does
([Secrets management](secrets-management.md)). A kernel vulnerability, since containers share the
host kernel. Outbound network access, which is egress control
([Phase 8 — Networking](../../08-infrastructure-and-delivery/cloud-networking.md)). And an interpreter
running code from a writable `tmpfs`.

Recommendation, given those cases: every service gets the non-root user, root-owned code and
dependencies, `--read-only` with a sized `tmpfs` where it must write, `--cap-drop ALL` with nothing
added back unless a test shows the need, `no-new-privileges`, the default seccomp profile, and memory
and PID limits. Distroless or Alpine where the team has a way to debug without a shell.

## Failure modes & operational cost

- **Code or dependencies owned by the runtime user.** The Find the bug; the same happens with
  `COPY --chown=app` of the source tree, or a virtual environment created after `USER`.
- **Failures moved somewhere quiet.** The upload `400` above logged nothing on the server; test every
  write path (uploads, temporary files, caches) under `--read-only` before production.
- **Flags lost between environments.** Restrictions set in one compose file or manifest and not in
  another; the image should be safe without them, and policy (admission control in Kubernetes) should
  require them.
- **A memory limit hit under normal load** is an OOM kill and a restart loop; size it from
  measurements.
- **Cost:** a `tmpfs` per writable path, a debugging procedure for shell-less images, and a check
  in CI or admission control that the flags are present.

## Open questions / to verify

Checked in this session on Docker 29.10.1 (Linux 7.0): every row of both tables; the default
capability set and the port sysctl; tmpfs mount options and `noexec`; the read-only behaviour of both
services (FastAPI 0.168.3, uvicorn 0.58.0, python-multipart 0.0.37; Node 24.24.0); the Find the bug
and its fix. Read 2026-12-20: Docker run reference (default capabilities, OOM), Docker seccomp page,
OWASP Docker Security Cheat Sheet (Rules #1–#4, #7, #8). Not checked:

- Kubernetes `securityContext`, Pod Security Standards, PID limits in Kubernetes, and ephemeral
  containers are docs-only.
- No syscall blocked by the default seccomp profile was exercised; the profile's contents per Docker
  version were not compared.
- The size threshold at which Starlette spools an upload to disk was not measured (500 kB stayed in
  memory, 2 MB did not); rootless Docker and user namespaces were not tried.

## Sources

- [OWASP — Docker Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Docker_Security_Cheat_Sheet.html)
- [Docker — Running containers (capabilities, resource limits)](https://docs.docker.com/engine/containers/run/)
- [Docker — Seccomp security profiles](https://docs.docker.com/engine/security/seccomp/)
- [Docker — `docker container run` reference (`--read-only`, `--tmpfs`, `--pids-limit`)](https://docs.docker.com/reference/cli/docker/container/run/)
- [Linux — capabilities(7)](https://man7.org/linux/man-pages/man7/capabilities.7.html)
- [Linux kernel — No New Privileges Flag](https://docs.kernel.org/userspace-api/no_new_privs.html)
- [Kubernetes — Configure a Security Context for a Pod or Container](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/)
- [Distroless container images](https://github.com/GoogleContainerTools/distroless)
- [CWE-250 — Execution with Unnecessary Privileges](https://cwe.mitre.org/data/definitions/250.html)
