---
name: deploy-to-komuta
description: Validate, plan and publish this stack on Komuta from komuta.yaml using the Komuta MCP tools, with secrets entered as prompt secrets. Use when the user wants to deploy or update the stack on Komuta.
---

# Publish to Komuta

Prerequisites: the Komuta MCP is connected in the Claude session; the target project **already exists** on Komuta (`apply.createMissingProject: false`); the repo is on a git connection Komuta can reach.

1. Local checks (all must be clean):
   ```bash
   python -m pytest -q tests
   python <stack-spec>/tools/validate_stack.py .
   python -m stack_kit doctor
   ```
2. The user-specific placeholders in `komuta.yaml` (`target.project`, `target.connections.git`, `source.repository`) do not have to be filled by hand: when the user pastes or uploads the YAML in the Komuta console (console.komuta.io/stacks/new) and presses **Create plan**, the console first opens a window that asks for the values the YAML leaves open and writes the answers into the YAML. It asks for: placeholders `<name>` (a letter first, only ASCII letters/digits/space/`_`/`.`/`-`, at most 63 characters); `target.project` (project picker); `target.connections.git`/`registry` (connection picker); every other value as free text (left empty = kept as it is); a placeholder inside `services[].source.repository` (e.g. `https://github.com/<user>/repo.git`) as a single pick from the Git connection's repo list; and, when missing from the YAML, `target.project` (always) and `target.connections.git`/`.registry` (only when a service is built from source). Nothing runs until the user approves the plan. Filling the file by hand first stays possible and optional. If the repo is public, a template link opens the file directly: `https://console.komuta.io/stacks/new?template=<GitHub blob or raw link>` (the file must be public, at most 1 MiB; this repo is private for now, so the link only works once it is public).
   - **Never use `<...>` in a comment at the end of a value line** (for example `- name: hook-secret   # webhook (/hook/<name>)`): the console reads it as a placeholder and asks a pointless question. Use `{name}` or plain words there. Full comment lines are not scanned.
   - **Never write a placeholder with non-ASCII (Turkish) letters or a `/`** (for example `<proje/ad>`, `<ğ>`): the console does not ask for it, so it would stay in the plan as literal text.
   - A value that is truly unknown before the first deploy is asked as free text: tell the user to leave it empty and fill it in the service settings after the first deploy.

   **Never write** a secret value: `BRIDGE_TOKEN`, `HOOK_SECRET`, `TELEGRAM_BOT_TOKEN`, `*_TOKEN`, `*_SECRET` are always bound through `secrets` (source `prompt` or `generate`) + `valueFrom.secret`.
3. With the Komuta MCP, in order (show the output of each step to the user):
   1. `komuta_validate_stack`: validate the manifest; fix any error and repeat.
   2. `komuta_plan_stack`: show what will be created/changed; the user enters prompt secrets here / in the Komuta UI.
   3. `komuta_apply_stack`: **only after the user has explicitly approved the plan.**
   4. `komuta_get_stack_run`: follow the run's status.
4. After publishing: `GET https://<service-address>/health` → `{"ok": true, ...}`; for protected endpoints use `Authorization: Bearer <BRIDGE_TOKEN>`.

Rules: never apply without the user's approval; never write secrets into chat history, files or commits; on stacks that move money, do not change the default mode (e.g. `MODE=demo`).

Note: this skill was not tried with a real Komuta apply while the kit was developed (the repos are not published yet); the tool names were taken from the Komuta MCP tool list.
