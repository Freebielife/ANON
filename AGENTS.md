# ANON Observatory repository

This repository contains the standalone ANON TON token observatory, generated from the local TON Observatory Template source snapshot (engine 1.3.0). The initial repository commit contains the recoverable template baseline.

For project changes, follow [docs/BRANDING_STANDARD.md](docs/BRANDING_STANDARD.md) and [docs/PROJECT_WORKFLOW.md](docs/PROJECT_WORKFLOW.md). Keep the master address and token identity in `project.json`; do not add another project's badges, wallets, artwork, staking, or token settings. Preserve the approved ANON project links and TONecoFlags #039.

Before publication, rebuild `index.html` with `python3 build.py`, run `python3 verify.py`, and check the actual HTML at desktop and mobile widths, navigation, links, buttons, overflow, and embedded assets. Do not publish a page with stale token identity or missing generated resources.
