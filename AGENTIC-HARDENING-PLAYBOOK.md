# Agentic Playbook — Harden Any Docker Image From the Inside Out

**Audience:** an LLM coding agent OR a careful human operator.
**Input you bring:** one containerized service you want to run hardened.
**Output you must reach:** the same service serving correctly, but non-root,
read-only, minimal caps, no-new-privileges, pinned image, and only the writable
scratch it truly needs. Every step below has a hard GATE you must pass before
moving on.

> This playbook is the result of a real, costly outage (2026-08-09). It exists
> because three prior agents turned a reversible Docker hardening change into a
> multi-hour failure. The rules here are the difference between that and a clean
> bring-up. Follow the ORDER. Do not skip gates. Do not compress steps.
>
> Companion config: `hardened-compose.template.yml` (same directory).

---

## 0. What "inside-out hardening" is, and is not

You are bounding the **blast radius of a compromised process**. Controls:

- **Non-root** — the process has no permission to mutate the host it runs on.
- **Read-only rootfs** — the process cannot write its own container filesystem.
- **Drop capabilities** — the process has only the kernel rights it uses.
- **No-new-privileges** — nothing in the process can escalate (no setuid jumps).
- **Pinned image** — you serve exactly the bytes you vetted, forever.

What this playbook does **NOT** touch (do not confuse the two):

- **Bad model/plugin output** (prompt injection). That is an *agent-layer* problem
  (least-privilege MCP, gate high-impact actions). Container isolation does not help.
- **The outside-in firewall** (ingress/egress ACL). Layer that separately.
- **Secrets management.** Inject secrets via env or a secret store, never baked in.

---

## 1. The non-negotiables (bits that each cost real debugging)

Read these once, then honor them in every step:

1. **Non-root needs a REAL user in the image.** An arbitrary `--user 1000:1000`
   with no `/etc/passwd` entry crashes apps that call `getpass.getpwuid()` →
   `KeyError: 'getpwuid(): uid not found'`. Use the image's shipped user, or build
   a derived image that `useradd`s one. Verify BEFORE you launch:
   ```bash
   docker run --rm --entrypoint sh <img> -c 'id'
   ```
2. **`--read-only` needs a writable shadow for the WHOLE `$HOME`.** Apps write
   many dot-dirs under `$HOME` (`.cache`, `.triton`, `.config`, JIT dirs). Bind a
   persistent host dir to the full home, not just one subdir — partial shadowing
   fails on the next dot-dir.
3. **Pin the digest, never `:latest`.** `docker rm -f` + `docker run` re-pulls on
   recreate; a tag drift silently changes what you serve. Capture the digest first:
   ```bash
   docker image inspect <img> --format '{{json .RepoDigests}}'
   ```
4. **tmpfs for JIT scratch MUST be `exec`.** Docker tmpfs is noexec by default;
   a JIT engine `dlopen`ing a compiled `.so` from `/tmp` fails with
   `failed to map segment from shared object`. Write `/tmp:rw,exec,...`.
5. **GPU needs `--gpus all`, never `--privileged`.** The nvidia-container-toolkit
   only injects devices on `--gpus`. `--privileged` alone can leave CUDA empty.
6. **Never delete the working container before the replacement serves.** Stop +
   **rename** it (`docker rename X X_old`); delete only after HTTP 200 on a real call.
7. **Bridge does not auto-publish ports.** If you drop `-p` while hardening, a
   fully-loaded "Up" container answers connection-refused. Verify the mapping.

---

## 2. Pre-flight: discovery (do all of these first)

Capture the CURRENT state so you can roll back, then learn the values you need.

```bash
# 1. Record current spec (image, user, caps, net, mounts, ports) for rollback:
docker inspect <container> --format '{{json .Config}} {{json .HostConfig}}' > /tmp/container-before.json

# 2. Image digest to pin:
docker image inspect <img> --format '{{json .RepoDigests}}'

# 3. Real non-root user shipped in the image:
docker run --rm --entrypoint sh <img> -c 'id'

# 4. What the app writes (plan your writable home + scratch):
#    Read the app docs / trace it. Do NOT guess 3+ locations; you will miss one.
```

---

## 3. Bring-up ladder — one variable per rung

**Rule: change exactly ONE security variable per bring-up, gate it, then proceed.**
Do not reach for the full hardened end-state in a single `docker run`. The whole
method exists because the single-shot approach is what fails.

| Rung | Goal | What to verify before next rung |
|------|------|---------------------------------|
| R1 | App RUNS unhardened (your existing launch) | HTTP 200 + a real functional call |
| R2 | **Non-root** only | Still serves (same functional call) |
| R3 | + **digest-pin** (no tag) | Same image ID your vetting used |
| R4 | + **read-only rootfs** + writable shadow | Still serves |
| R5 | + **cap-drop ALL** + minimal adds | Still serves |
| R6 | + **no-new-privileges** | Still serves |
| R7 | + **tmpfs `exec` scratch** (if app JITs) | Still serves |
| R8 | + restore `unless-stopped` / publish ports | Service survives restart; port reachable |

At each rung, keep the previous container as `*_old`. **Rename-before-replace:**
you must be able to start exactly what you had before. Delete `*_old` only after
the new rung's gate passes.

---

## 4. The gate (do this at EVERY rung, never skip)

A real functional check — not just "container is Up" or a health endpoint.

```bash
# Reachability:
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:<port>/<your-health-path>

# REAL functional call (send actual work the app does — for an LLM, a chat turn):
<issue a real request that exercises the pipeline>

# No crash-loop:
docker inspect --format '{{json .RestartCount}}' <name>      # expect 0

# POSTURE is actually enforced (assert, don't trust the compose):
docker inspect <name> --format \
  'user={{.Config.User}} ro={{.HostConfig.ReadonlyRootfs}} cap_drop={{json .HostConfig.CapDrop}} cap_add={{json .HostConfig.CapAdd}} newpriv={{json .HostConfig.SecurityOpt}} tmpfs={{json .HostConfig.Tmpfs}} ports={{.HostConfig.PortBindings}}'
```

**Expected-good** (example) and **must-fail** values:
- user must be non-root (NOT `"0"` / empty).
- ro must be `true`.
- cap_drop must include `ALL`.
- newpriv must include `no-new-privileges:true`.
- If your app needs GPU, node must be reachable (functional call returns work).
- **Negative case that proves your posture is real:** temporarily run WITHOUT the
  hardening (e.g. root + privileged) and confirm the assert output DIFFERS. If it
  does not differ, your compose is not actually being applied — fix that before
  proceeding. (A config you think is hardened but isn't is the worst state.)

---

## 5. If a rung breaks: the one-variable rule

Stop. Do NOT relaunch repeatedly with different flags (that is how a controlled
experiment degrades into unbounded searches).

1. Read the logs for the **first root-cause string**:
   ```bash
   docker logs <name> 2>&1 | head -80
   ```
2. Classify the string, apply the ONE fix, retry the SAME rung only.
   - `getpwuid(): uid not found` / `KeyError` → non-root user is not real → fix
     user (must #1).
   - `Read-only file system` / `getpwuid failed` under home → missing/partial
     `$HOME` shadow → fix writable home (must #2).
   - `failed to map segment from shared object` on `/tmp/*.so` → tmpfs noexec →
     add `exec` (must #4).
   - `connection refused` while container is "Up" → missing port publish (must #7).
   - `CUDA` / `device not found` → missing `--gpus` (must #5).
3. Re-gate (§4). Only then attempt the next rung.

If one security flag is inherently incompatible with your app (rare), document the
exact flag and why, and stop at the previous rung. Do NOT silently revert to
`--privileged` as a default — that undoes the whole point.

---

## 6. Rollback (mechanism, not a paragraph)

You are ready to experiment only if you can return to a known-good state.

```bash
# Before touching anything:
docker inspect <name> > /tmp/container-before.json

# To experiment safely:
docker rename <name> <name>_old
# ... bring up the hardened twin ...  gate it (§4) ...
# Only after the gate passes:
docker rm -f <name>_old
# If the twin fails and you cannot fix in ~2 attempts:
docker start <name>_old        # you lost nothing
```

**If you ever find yourself about to `docker rm` the only working container
before the replacement is proven: stop. That is the exact move that caused the
multi-hour outage this playbook encodes.**

---

## 7. Hardening-specific gotchas (brief)

- **Bridge vs host networking.** Use bridge + `-p` for single-node so your
  outside-in ACL applies. Use **host** networking only for multi-node fabrics
  (RoCE/InfiniBand) where bridge breaks the path — do not copy one into the other.
- **InfiniBand / RDMA** (if you use it): `--privileged` reduces to ONE capability —
  `IPC_LOCK` (+ the `/dev/infiniband` device). Do NOT keep full `--privileged`.
- **GID index is live host state, not a constant.** For RoCE, the GID table
  (`/sys/class/infiniband/<hca>/ports/1/gids/N`) can renumber after link flaps or
  repeated kill cycles. Verify per boot; do not trust last week's value.
- **Persistence of JIT/autotune caches.** If you bind `$HOME` to a host volume
  (not tmpfs), you also preserve expensive compile/autotune caches across restarts.
  Prefer that for anything that compiles at first boot.

---

## 8. Verify you are actually done

Checklist — all must hold:

- [ ] Functional call returns real work (gate §4), not just "Up".
- [ ] `docker inspect` posture asserts match your intended values.
- [ ] Negative case (§4) proved the config is really applied.
- [ ] Image is digest-pinned; container image ID equals your vetted image.
- [ ] `*_old` containers removed; `restart-count` is 0.
- [ ] You documented the exact flags you had to customize for THIS app.

---

## 9. What could still bite you (honest scope)

- This playbook makes your container **hardened**. It does NOT guarantee your app
  runs under hardening — you must walk the ladder and fix what its code does.
- It does NOT firewall the outside-in path, sanitize untrusted model output, or
  manage secrets. Those are separate, deliberate layers.
- "Hardened" here means bounded and reproducible — not a formal CVE zero. It is a
  strong, honest-in-scope posture, not an overclaim.

---

*Derived from a live, verified hardening of a dual-node LLM serve (2026-08-09)
that followed a multi-hour outage caused by doing this the wrong way. The
principles here are the lessons from that incident, generalized so any image can
be hardened the same disciplined way.*
