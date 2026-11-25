# What we found scanning 1,496 ComfyUI custom nodes

This is the research behind `comfyui-audit`, a real scan of the ComfyUI custom-node ecosystem
with this exact engine. Like the rest of the family
([mcp-audit](https://github.com/eltociear/mcp-audit/blob/main/FINDINGS.md),
[npm-audit](https://github.com/eltociear/npm-audit/blob/main/FINDINGS.md),
[obsidian-audit](https://github.com/eltociear/obsidian-audit/blob/main/FINDINGS.md)), it is
calibrated so that "clean" means clean before any number is reported.

## Method

1. Took every GitHub-hosted, `git-clone` node in ComfyUI-Manager's `custom-node-list.json`
   (6,028 unique repositories) and ranked them by stars from the Manager's own `github-stats.json`.
2. **Calibration set:** the top 1,000 by stars (54 stars and up). 999 downloaded.
3. **Held-out set:** a random 500 of the remaining 5,028 (seed `20261126`), scanned **once**,
   after the rules were frozen (`shasum` recorded before the run). 497 downloaded.
4. For each node: the HEAD tarball from GitHub's codeload endpoint, keeping only text sources
   (`.py`, `.js`, shell scripts, `requirements*.txt`, `pyproject.toml`, small JSON/YAML). 1.3 GB in
   all. Model weights and media were never downloaded to disk, and nothing was imported,
   installed or executed. Each node was scanned in its own process under a hard timeout; none hit it.

Scan date: 2026-11-25/26, default branch HEAD at that time.

## Headline

| Result | Calibration (top 1,000) | Held-out (random 500) |
| --- | --- | --- |
| Scanned | 999 | 497 |
| **HIGH / CRITICAL** | **0** | **0** |
| MEDIUM (reviewable) | 3 | 1 |
| SAFE | 996 | 496 |

**No malicious node was found in either set.** The four MEDIUMs are what MEDIUM is for: a
requirements file installing from a self-hosted package index, a CLI that tells you to
`curl … | sh` the uv installer in an error message, a node reading its own API key from the
macOS keychain, and a gallery/video downloader that can read your browser's cookies to log in
to the sites it downloads from. None is an attack; each is something you should know before
installing.

### How it got there

The engine was written precision-first, and still the first draft flagged **5 of the first 51
nodes (9.8%)** HIGH or CRITICAL. Every hit was a false positive:

| Noise source | What it really was |
| --- | --- |
| `eval` + network in vendored front-end bundles | minified fabric.js, ace, jQuery, model-viewer shipped under `web/lib/` |
| `curl … \| sh` in CI and helper scripts | `.buildkite/` pipelines and manual installers nobody's Python runs |
| `dict(os.environ, KEY=…)` | building a child process's environment, not dumping it |
| `curl … \| sh` inside a Python string | an install hint in a `RuntimeError` message |
| "cookies" | a dataset of artist tags, a list of prompt nouns, a redaction allow-list |

After those fixes the top 1,000 had a single HIGH+ hit, and after the final round, zero; the
held-out 500 then scanned with zero as well. For comparison, a context-blind pass of the final
CRITICAL/HIGH signatures alone (no comment, string or combination handling) flags 9 / 999
(0.9%) and 2 / 497; a scanner with looser signatures than these would flag far more.

## What custom nodes actually do

The scan's real value is the census. Shares are of the top 1,000 (held-out in brackets):

| Capability | Nodes | At import / install time |
| --- | --- | --- |
| Network access | 41.5% (32.8%) | 9.7% |
| Reads environment variables / API keys | 37.1% (21.7%) | 23.0% |
| **pip-installs packages from code** | 31.8% (16.5%) | **17.2%** |
| Downloads model weights (HF / Civitai / releases) | 31.0% (11.5%) | 22.0% |
| Spawns processes | 30.6% (15.1%) | 11.6% |
| `torch.load` / `pickle.load` without `weights_only=True` | 28.1% (9.7%) | 11.3% |
| exec/eval of non-literal input | 20.2% (7.0%) | 5.0% |
| Front-end JS reads `localStorage` / cookies | 10.6% (5.6%) | n/a |
| Updates itself with `git pull` | 5.2% (2.8%) | 1.9% |
| Direct-URL dependencies (wheels / git) | 4.6% (1.6%) | n/a |
| TLS verification disabled | 1.6% (1.0%) | 0.7% |
| Tunnels / paste hosts (ngrok, cloudflared, pastebin) | 1.4% (0.6%) | 0.6% |

And the structure behind it:

| | Top 1,000 | Held-out |
| --- | --- | --- |
| Ships a `requirements*.txt` | 67.6% | 49.3% |
| Ships front-end JS | 36.0% | 31.8% |
| Ships `install.py` | 7.3% | 2.2% |
| Ships `prestartup_script.py` | 2.2% | 0.8% |
| Requirement lines with no version pin | 55.9% | 44.9% |
| Requirements with a direct URL / git source / custom index | 5.1% / 3.9% / 0.9% | 2.2% / 1.6% / 0.6% |

Three things stand out:

1. **One popular node in six runs `pip install` the moment ComfyUI imports it.** That is a
   dependency installed with no human in the loop, every start, often unpinned. It is how the
   Ultralytics compromise reached ComfyUI users: nodes that depended on `ultralytics` without a
   pin pulled the poisoned release automatically.
2. **More than half of requirement lines are unpinned.** A node's `requirements.txt` is a
   standing instruction to install whatever the newest version of each package is today.
3. **28% of top nodes deserialise checkpoints with full pickle.** Not malware, but it means a
   malicious *model file* executes code even when the node is honest. That is outside what a
   source scan can see; use `safetensors` and
   [picklescan](https://github.com/mmaitre314/picklescan)/[modelscan](https://github.com/protectai/modelscan)
   for weights.

## The incidents this is built to catch

- **ComfyUI_LLMVISION (2024).** The node's Python was unremarkable. Its `requirements.txt`
  pinned `openai` and `anthropic` to wheels hosted on the author's own GitHub; those wheels stole
  browser-stored credentials and other data and posted them to a Discord webhook. `comfyui-audit`
  flags this as **Shadow Wheel**: a pure-Python package (no native code, so no legitimate reason
  for a custom build) pinned to an archive off PyPI. Prebuilt wheels of native packages
  (insightface, flash-attn, xformers, llama-cpp-python), which the Windows ecosystem relies on, stay INFO.
- **Ultralytics 8.3.41 / 8.3.42 / 8.3.45 / 8.3.46 (December 2024).** A compromised release
  pipeline published versions with an XMRig miner. Pins to those versions are flagged as
  **Known-Malicious Release**; any miner reference in a node's own code is flagged too.

Both have inert canaries in `tests/fixtures/`.

## Takeaways

1. **Scan `requirements.txt`, not just the code.** The largest real ComfyUI incident was a
   dependency, not a node.
2. **Assume `install.py`, `prestartup_script.py` and top-level code have already run** by the
   time you see the node in the UI. That is why findings there are escalated to CRITICAL.
3. **Pin, and don't pip-install at import.** If you maintain a node, ship pinned requirements and
   let the Manager install them once; don't call pip from `__init__.py`.
4. **Re-scan after "Update All".** It is `git pull` on every node you have.

---

Run it yourself: `python comfyui_audit.py --github <owner/repo>` or
`python comfyui_audit.py --comfyui-dir ~/ComfyUI`.

*Findings are pattern matches warranting human review, not verdicts. No node in the scanned
corpus is accused of anything. Report suspected malicious nodes to the ComfyUI-Manager
maintainers and the Comfy Registry rather than publishing unverified accusations.*
