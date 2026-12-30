<div align="center">

<h1>Ownpass</h1>

<p><strong>Local-first password manager, passkey &amp; SSH agent, and zero-plaintext CLI/MCP for macOS &amp; iOS.</strong></p>

<p>
  <a href="https://getownpass.app">Website</a> ·
  <a href="https://getownpass.app/docs">Docs</a> ·
  <a href="https://getownpass.app/privacy">Privacy</a> ·
  <a href="https://github.com/getownpass/homebrew-tap">Homebrew Tap</a>
</p>

</div>

<p align="center">
  <img src="https://getownpass.app/screenshots/hero-macos-en-1600.webp" alt="Ownpass for macOS" width="76%" />
  &nbsp;&nbsp;
  <img src="https://getownpass.app/screenshots/hero-ios-en-640.webp" alt="Ownpass for iOS" width="19%" />
</p>

## Core Features

- **Local-first encryption** — Your vault lives in an encrypted SQLite database on device. Master keys never leave your hardware.
- **End-to-end encrypted sync** — Ciphertext-only sync across macOS and iOS via iCloud (CloudKit) or your own local Mac Hub over the LAN.
- **Passkey & TOTP autofill** — Native system AutoFill and Safari / Chrome extensions for passwords, passkeys, and verification codes.
- **Native macOS SSH agent** — Serve SSH keys directly from your vault with per-request biometric approval and no plaintext private keys on disk.
- **Zero-plaintext AI agent CLI & MCP** — Inject credentials into processes and MCP tool workflows at runtime without exposing secrets to LLM context or shell history.

## Quick Install

Install the `ownpass` CLI via Homebrew:

```sh
brew install getownpass/tap/ownpass
```

Or install directly with the shell script:

```sh
curl -fsSL https://getownpass.app/install.sh | sh
```

## Support

Questions, bug reports, or security inquiries: [support@getownpass.app](mailto:support@getownpass.app)
