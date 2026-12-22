# Product: iac-talos-cluster

**What:** Reusable OpenTofu/Terraform module that renders the Talos machine configuration of every node from one node map. It declares only `data` sources, so a plan never changes a node; it shows whether the rendered configuration still equals the last one. Rollout happens outside the module (`talosctl`).

**For whom:** the platform owner, to keep the homelab cluster's node configuration reproducible; consumed by the live-infra repository.

**What good looks like:**
- the render is reproducible from inputs, and a plan shows any drift from the last render;
- no secret is ever printed.

**Out of scope:** applying configuration to nodes, cluster add-ons.
