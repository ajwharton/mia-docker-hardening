# mia-docker-hardening

Harden any Docker service from the inside out: non-root, read-only rootfs,
minimal Linux capabilities, no privilege escalation, pinned image, writable only
where the process truly needs it.

This is a **discipline and a template**, not a magic drop-in. It packages the
lessons of a real production failure so the same mistake is not repeated.

## Why this exists

On 2026-08-09 a routine, reversible Docker hardening change on a dual-node LLM
serve became a multi-hour production outage. The cause was not technical scarcity —
not "hardening is impossible on this hardware." It was **process failure**:

- A working deployment was deleted before its replacement was proven
  (the rollback contract was violated).
- The change was attempted as a monolith — every security flag at once — instead
  of one variable at a time behind a known-good baseline.
- Three autonomous operators chased invented narratives (a "lost image", phantom
  networking faults) while a known-good launch path sat unused in the repo.
- Nobody ranked sources of truth; contradictory notes produced a `docker run`
  that matched no prior success.

The incident closed only when the priorities were reversed: **restore known-good
first, harden one rung at a time, rename (never delete) the working container
until each step proves itself.** This repo is the honest, generalized distillation
of that process.

## Why these controls

Each control bounds the blast radius of a compromised process — code or a model /
plugin it loads:

- **Non-root** — a rogue process cannot mutate the host it runs on.
- **Read-only rootfs** — a rogue process cannot rewrite its own image.
- **Capability drop (`ALL`, then re-add)** — a rogue process has only the kernel
  rights it can justify.
- **No-new-privileges** — nothing inside can escalate through setuid.
- **Digest-pinned image** — you serve exactly the bytes you vetted, forever.

Two things this deliberately does **not** do — do not misread the scope:

- It does not sanitize model/plugin output (prompt injection). That is an
  *agent-layer* problem (least-privilege MCP, gate high-impact actions), not a
  container one.
- It does not firewall the *outside-in* path. Pair this with an ingress/egress
  ACL; one without the other leaves a side open.

## Files

| File | What it is |
|------|-----------|
| `AGENTIC-HARDENING-PLAYBOOK.md` | The procedure. Follow its ladder: one security variable per bring-up, a hard functional gate at every rung, an explicit one-variable failure rule, and rollback as a mechanism (rename-before-replace). |
| `hardened-compose.template.yml` | The self-describing Docker config. Over-commented, with `MUST:`/`example:` markers and embedded discovery commands so a reader can fill it on the first try. Validates with `docker compose config` as written. |

## How to use

1. Read the playbook. Do not skip its gates.
2. Copy the template. Fill every `MUST:` / `example:` value for your own image
   and app (each comment tells you how to discover the value).
3. Deploy and verify with the playbook's gate — including the **negative case**
   that proves the posture is real. A config you believe is hardened but is not
   is the worst possible state.

## Honest scope

"Hardened" here means **bounded and reproducible** — a strong, honest-in-scope
posture, not a formal zero-CVE claim. The playbook makes your container hardened;
it does not guarantee your app *runs* under hardening — you walk the ladder and fix
what your own code does. Secrets management and the outside-in firewall are
separate, deliberate layers, not handled here.

## Provenance & license

Written from a verified production deployment (dual-node Tensor-Parallel, 1M
context, 2026-08-09) and the incident that preceded it. MIT — take it, adapt the
`MUST:` values to your stack, and use it.
