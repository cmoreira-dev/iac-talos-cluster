# iac-talos-cluster: Talos machine configuration of a cluster (render only)

Reusable OpenTofu/Terraform module that renders the Talos machine configuration of every node from one node map. It declares only `data` sources, so a plan never changes a node; it shows whether the rendered configuration still equals the last one. Rollout happens outside the module (`talosctl`).

This repo is PUBLIC: no IPs, hostnames, domains, account or client ids, node names, secret paths or private repo
names in code, docs or commits. Environment values live in the consumer's Terragrunt inputs, never here.

## Map

| Path | What |
|---|---|
| `module/` | the module (inputs in `variables.tf`) |
| `docs/` | module docs (Backstage TechDocs, `mkdocs.yml`), product, decisions, log |
| `.github/workflows/ci.yml` | the gates below on every pull request |
| `renovate.json` | provider bumps |

Providers: `siderolabs/talos`; OpenTofu `>= 1.10.0`.

## Gates

```bash
tofu fmt -check -recursive
(cd module && tofu init -backend=false -input=false && tofu validate)
```

CI runs the same in `.github/workflows/ci.yml`. Do not commit `.terraform/`; a `.terraform.lock.hcl` changed only
by a local `init` is not part of the change.

## Conventions

- Consumers pin a semver tag (`?ref=vX.Y.Z`), never `main`. Release: merge to `main` through a pull request, then tag
  the merge commit (`git tag vX.Y.Z && git push origin vX.Y.Z`): patch for fixes and docs, minor for new inputs or
  resources, major for breaking input changes or anything that destroys. Renovate opens the bump in the consumer,
  and merging that bump applies it, so its plan is the real review.
- Every input documented in [docs/index.md](docs/index.md) when it is added or changed.
- Code, comments, docs and commit messages in English.

## Guardrails

- Only `data` sources: never add a resource that applies configuration to a node.
- The machine secrets bundle goes into the rendered output (sensitive): never print it, never commit it.
- Keep `kubernetes_version` equal to the running nodes; Talos upgrades that add defaults (see the notes in [docs/index.md](docs/index.md)) must keep old nodes' behaviour.
- Rollout is outside: `talosctl apply-config --dry-run` per node, workers first, control plane last.
- Paths in `.agents/protected-paths.txt` need a human sign-off: the module itself (a consumer applies it), CI and
  the agent files. `agent-guard` fails on them and ai-review sends the pull request to a human.

## Docs and memory

- [docs/index.md](docs/index.md): inputs, rules, adoption. [docs/PRODUCT.md](docs/PRODUCT.md): what it is for.
- [docs/adr/](docs/adr/): decisions. [docs/LOG.md](docs/LOG.md): what shipped and how it was checked.
- [specs/](specs/README.md) for features; [evals/](evals/README.md).
- Skills: `.agents/skills/` (`write-spec`, `start-task`, `finish-task`).
