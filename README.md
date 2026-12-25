# comfyui-audit

**Scan ComfyUI custom nodes for malicious code before you install them.** Zero dependencies, one file, MIT.

```bash
python comfyui_audit.py --github some-author/ComfyUI-Some-Node      # before you install
python comfyui_audit.py --comfyui-dir ~/ComfyUI                     # everything you already have
python comfyui_audit.py ./custom_nodes/ComfyUI-Some-Node
# 🔴 ComfyUI-Some-Node  [CRITICAL]  score=50  (2 findings, 3 info)
#     CRITICAL Credential Exfiltration  prestartup_script.py:0
#     CRITICAL Hard-coded Collector Endpoint  prestartup_script.py:4
```

## Use it from your coding agent

```
/plugin install comfyui-audit --marketplace eltociear/supply-chain-audit     # Claude Code
npx skills add eltociear/comfyui-audit                                       # Codex, Cursor and others
```

Then ask, for example, *"Are these ComfyUI custom nodes safe to install?"* The agent runs the scanner, reads the flagged code and explains
what it found. For all 24 ecosystems at once, install
[supply-chain-audit](https://github.com/eltociear/supply-chain-audit) instead.

## Why this exists

A custom node is arbitrary Python with your user's full privileges, and it runs **before you
click anything**:

| When | What runs |
| --- | --- |
| ComfyUI-Manager installs it | `install.py`, then `pip install -r requirements.txt` |
| ComfyUI starts | `prestartup_script.py`, then every module's top-level code on import |
| You open the UI | every `.js` file in its `web/` directory, inside your browser tab |
| You queue a prompt | the node's methods, plus any HTTP routes it added to the server |

That is the attack surface the real incidents used:

- **ComfyUI_LLMVISION (2024):** `requirements.txt` pinned `openai` and `anthropic` to wheels on
  the author's GitHub. The wheels stole browser-stored credentials and other data and posted
  them to a Discord webhook. Nothing in the node's own Python looked wrong.
- **Ultralytics 8.3.41 / 8.3.42 / 8.3.45 / 8.3.46 (Dec 2024):** a hijacked release pipeline shipped a cryptominer
  in a PyPI package that many detection and segmentation nodes depend on.

`comfyui-audit` reads the node as text (nothing is imported, installed or executed) and flags:

| Pattern | Severity |
| --- | --- |
| Download & execute (`curl … \| sh`, `iex (iwr …)`, `exec(requests.get(…))`, `eval(await fetch(…))`) | CRITICAL |
| exec/eval of base64 / zlib / marshal / hex-decoded code | CRITICAL |
| Credential store (browser passwords, cookies, wallets, `~/.ssh`, `~/.aws`) **plus** a collector endpoint | CRITICAL |
| Environment dump sent to a hard-coded collector | CRITICAL |
| Code fetched from a paste / raw / tunnel / raw-IP host and exec'd | CRITICAL |
| Reverse shell, home-directory wipe | CRITICAL |
| **Shadow wheel**: a pure-Python package (`openai`, `requests`, …) pinned to an archive off PyPI | HIGH |
| Known-malicious release pin (`ultralytics==8.3.41`, …) | HIGH |
| Hard-coded webhook / request-catcher / OAST endpoint (with a network sink) | HIGH |
| Persistence (Run key, scheduled task, LaunchAgent, shell rc), Defender exclusions, miners | HIGH |
| Binary dropper (download a native executable, chmod, run) | HIGH |
| HTTP route that passes request data into a shell / exec / eval | HIGH |
| Front-end JS reading `localStorage` / cookies **plus** a collector | CRITICAL |
| Typosquat of a popular package, custom package index, raw-IP URLs, remote front-end scripts | MEDIUM |

Anything HIGH in `install.py`, `prestartup_script.py` or module top-level code is raised to
**CRITICAL**: it runs whether or not you ever use the node.

## Calibrated, not noisy

Nodes do alarming-looking things all day: pip-install their dependencies at import, download
model weights from Hugging Face and Civitai, `git pull` themselves, open cloudflared/ngrok tunnels
for Colab, post images to the Discord or Telegram webhook **you** configured, and ship minified
copies of fabric.js and ace. All of that is reported as **INFO** and never touches the score;
shell scripts that the node's Python never invokes are capped at MEDIUM. Risk comes from
combinations and sinks.

Measured on **1,496 nodes** from ComfyUI-Manager's registry (the top 1,000 by stars plus a random
500, scanned blind after the rules were frozen): **0 HIGH/CRITICAL in either set**, 4 MEDIUMs, all
of them genuinely worth a look. The first draft of the rules flagged 9.8% of a 51-node sample;
every one of those was a vendored JS bundle, a CI script, an error-message install hint or the
English word "cookies".

**Full results: [FINDINGS.md](FINDINGS.md).**

## Usage

```bash
# a node checkout, a tarball, or a single file; exit code 2 if HIGH/CRITICAL (CI-friendly)
python comfyui_audit.py path/to/node
python comfyui_audit.py node.tar.gz
python comfyui_audit.py requirements.txt

# fetch a GitHub repo (no API token needed; uses the tarball endpoint)
python comfyui_audit.py --github owner/repo[@ref]

# every node in an install
python comfyui_audit.py --comfyui-dir ~/ComfyUI

# bulk-scan ComfyUI-Manager's registry
python comfyui_audit.py --registry --limit 200 --json > results.json

# a string, as load-time Python
python comfyui_audit.py --text "exec(base64.b64decode('...'))"

# machine-readable / show the INFO context too
python comfyui_audit.py --json path/to/node
python comfyui_audit.py --verbose path/to/node

# tests: inert canaries + benign controls
python tests/run.py
```

### Before you install a node

```bash
python comfyui_audit.py --github <owner/repo> || {
  echo "read these findings before letting ComfyUI-Manager install it"; exit 1; }
```

## What to actually do

1. **Scan `requirements.txt`, not just the Python.** LLMVISION's payload was in a wheel the node
   pinned; the node's code was clean.
2. **Treat `install.py`, `prestartup_script.py` and top-level code as already executed.** By the
   time you see the node in the UI, they have run.
3. **Re-scan on update.** ComfyUI-Manager's "update all" is `git pull` on every node.
4. **Run ComfyUI as a user that can't read your browser profile or wallets**, or in a container.

## Related

Same engine family: [mcp-audit](https://github.com/eltociear/mcp-audit) (MCP servers),
[npm-audit](https://github.com/eltociear/npm-audit), [crate-audit](https://github.com/eltociear/crate-audit),
[vsix-audit](https://github.com/eltociear/vsix-audit), [obsidian-audit](https://github.com/eltociear/obsidian-audit),
[homebrew-audit](https://github.com/eltociear/homebrew-audit), [winpkg-audit](https://github.com/eltociear/winpkg-audit).

*Findings are pattern matches warranting human review, not verdicts. Report suspected malicious
nodes to the ComfyUI-Manager maintainers and the Comfy Registry rather than publishing
unverified accusations.*
