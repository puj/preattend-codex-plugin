# Preattend for Codex

Send a private review from Codex. Rate an item or leave a note on your phone, then collect the reply in the original conversation.

## Install

Use one installation. If Preattend is already connected, check `/mcp` and `/hooks` first. Keep your existing setup if it works. This repository and the [download](https://www.preattend.com/connect#codex) contain the same 0.2.0 bundle.

Tested on WSL with Codex CLI 0.180.0. You need a Preattend account. The optional helper needs sh, curl, standard Unix tools, Python 3 or Node.js, and a compatible Codex host. Check that `codex queue --help` includes `--thread` and `--resume`.

```sh
codex plugin marketplace add https://github.com/puj/preattend-codex-plugin.git
codex plugin add preattend@preattend-local
```

For an extracted copy, replace the first command with `codex plugin marketplace add .` from the root of the folder. Keep the hidden .agents folder.

Open a fresh Codex session, check `/mcp` and authenticate Preattend. For phone or SSH sign-in, see [Connect](https://www.preattend.com/connect#codex). Keep sign-in links private.

## Optional reminders

Inspect the one PostToolUse command in `/hooks` or Settings → Hooks before trusting it. It runs [wake.sh](plugins/preattend/scripts/wake.sh) with the argument `codex`. Do not install a second watcher.

After a request or partial receipt, the helper checks that review at www.preattend.com. It sends its private status handle, thread identifier and helper version, and keeps a local process marker. It checks every few seconds at first and then about every 45 seconds for up to roughly a week. After Send it can queue a generic reminder and request a resume of the original thread, which can use your normal Codex allowance. This grants no approval and creates no hosted ChatGPT schedule.

Delivery depends on the local host. To collect manually, return to the same conversation and ask “Collect my feedback and confirm receipt in Preattend.” Only confirm a batch that matches the original request.

## Remove

Finish or close pending reviews first. A running watcher can outlive removal. Your account and reviews remain intact.

```sh
codex plugin remove preattend@preattend-local
codex plugin marketplace remove preattend-local
```

[Help](https://www.preattend.com/docs) · [Privacy](https://www.preattend.com/privacy)
