# mia-docker-hardening

Harden any Docker service from the inside out and the outside in, so that a
compromised component is **contained** rather than trusted.

This is a discipline and a reproducible template — not a magic drop-in.

## Why we built this

This repo is the artifact of a **red-team exercise**: validating a specific
supply-chain threat model against serving infrastructure.

Modern LLM serving stacks — such as vLLM — are large, complex supply chains. An
engine links dozens of components: packages, compiled kernels, samplers,
tokenizers, custom ops, and model archives fetched from registries and hubs. Any
one of those links can be tampered with upstream. The realistic worst case is not
a cosmetic bad answer; it is a **poisoned component executing arbitrary code
inside the serving process**.

That risk is sharper than it used to be, because the model is no longer a passive
predictor. It is increasingly an **agent**: it calls tools, reads and writes
files, and reaches out onto the network. So a supply-chain compromise of the
serving layer is not merely "the model gives wrong output" — it is a credible
**agentic attack vector**, a foothold from which an attacker can take actions on
the host, the LAN, or the WAN.

The container is the natural trust boundary for that compromise. The hypothesis
we set out to validate — and did — is that you can contain it by hardening the
container from **both directions**:

- **Inside out.** The serving process runs non-root, on a read-only rootfs, with
  nearly zero Linux capabilities, no privilege escalation, from a digest-pinned
  image, writing only where it strictly must.
- **Outside in.** An ingress/egress firewall restricts who can reach the service,
  and what the service can reach on the network.

Apply both, and even a poisoned component that executes is confined to a
read-only, unprivileged, firewalled sandbox. It cannot rewrite its own image, it
cannot escalate privileges, and it cannot roam the network. **The blast radius is
the container, not your host.**

This repo is the repeatable, honest-scope form of that containment posture: a
procedure and a template any human or agent can apply to their own image, with
verification that the posture is genuinely in force.

## What the controls do

Each control exists to bound the blast radius of a compromised process:

- **Non-root** — a compromised process cannot mutate the host it runs on.
- **Read-only rootfs** — a compromised process cannot rewrite its own image.
- **Capability drop (`ALL`, then re-add)** — a compromised process has only the
  kernel rights it can justify.
- **No-new-privileges** — a compromised process cannot escalate through setuid.
- **Digest-pinned image** — you serve exactly the bytes you vetted, so a tampered
  or force-pushed tag cannot silently slip in on re-pull.
- **Outside-in ACL** — bounds what a compromised process can reach on the network.

One honest boundary on scope: container hardening confines **code that executes**.
It does **not** sanitize text-level prompt injection at the agent layer. A poisoned
component that runs code is contained here; a merely persuasive model output that
tricks an external agent into a bad tool action is handled at the *agent* boundary
(least-privilege tools, human gates on high-impact actions). The two defenses are
complementary — one does not replace the other.

## Files

| File | What it is |
|------|-----------|
| `AGENTIC-HARDENING-PLAYBOOK.md` | The procedure. Follow its ladder: one security variable per bring-up, a hard functional gate at every rung, an explicit one-variable failure rule, and rollback as a mechanism (rename-before-replace). |
| `hardened-compose.template.yml` | The self-describing Docker config. Over-commented, with `MUST:` / `example:` markers and embedded discovery commands so a reader can fill it on the first try. Validates with `docker compose config` as written. |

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
what your own code does. Secrets management is separate. Layering order matters:
this is the *inside-out* and trust-boundary control; you add the *outside-in*
firewall on top, never in place of it.

## Provenance & license

Written from a live, verified production deployment of an LLM service (dual-node,
TP=2, 1M context, 2026-08-09) and the threat-model exercise that motivated it. MIT
— take it, adapt the `MUST:` values to your stack, and use it.
