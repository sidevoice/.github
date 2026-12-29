<!-- Header: profile/assets/readme-header*.svg, the Sidevoice brand's banner, as in every repository's README. -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/readme-header-on-dark.svg">
    <img alt="Sidevoice — Give your AI agent a voice. Keep the conversation." src="assets/readme-header.svg" width="750">
  </picture>
</p>

<h3 align="center">Less reading. More thinking.</h3>

<p align="center">
  A free, open source app for talking with the AI agents you already use.
</p>

<p align="center">
  Sidevoice turns the conversation you already have with your AI agent into a voice call.
  The agent keeps its context and keeps writing as usual; it also speaks its replies, and you answer by voice
  and can interrupt it — from the sofa, not only at your desk.
</p>

<p align="center">
  Works with Claude Code, Codex, Grok Build, GitHub Copilot, OpenCode 2 and OpenClaw · Open source (Apache&#8209;2.0)
</p>

<p align="center">
  <a href="https://sidevoice.ai"><b>sidevoice.ai</b></a> ·
  <a href="https://sidevoice.ai/#install">Download</a> ·
  <a href="#get-started">Get started</a> ·
  <a href="mailto:contact@sidevoice.ai">contact@sidevoice.ai</a>
</p>

## Get started

On the computer where your AI agents run:

1. [Download the app](https://sidevoice.ai/#install) and open it. It runs on macOS with Apple silicon (signed and
   notarized by Apple), Windows x64 and Linux x64 (Windows and Linux support is in beta). There is no phone app in a release yet.
2. When it asks where you use your agents, choose **This computer**, then **Prepare this computer**. You do not need
   to install Node.js or type any command.
3. Connect the agents you use, then ask your agent to join the voice call, and talk. Some agents need a restart or a
   new conversation first.

**Are your agents on another computer or a server, or do you not want the app on theirs?** Run this there instead. It
needs Node.js 18 or newer, on macOS with Apple silicon, Windows x64, or Linux x64/arm64 with glibc 2.28 or newer:

```sh
npx sidevoice install
npx sidevoice pair-device
```

The first command lists the agents it finds, and you choose which ones to connect. The second prints a one-time code:
in the app on your own computer, choose **Another machine** and enter it. `npx sidevoice uninstall` reverses the
install.

## Repositories

**What you install**

- [**sidevoice-connector**](https://github.com/sidevoice/sidevoice-connector) — runs next to your agents (npm:
  `sidevoice`; the app installs it for you on its own computer): their voice tools (an MCP server), and what installs
  and runs sidevoice-core.
- [**sidevoice-desktop**](https://github.com/sidevoice/sidevoice-desktop) — the app you call from, for macOS on
  Apple silicon, Windows x64 and Linux x64.

**What runs underneath**

- [**sidevoice-core**](https://github.com/sidevoice/sidevoice-core) — runs next to your agents: holds their
  conversations as text and events (the voice runs on your device), and decides which devices may connect.
- [**sidevoice-web**](https://github.com/sidevoice/sidevoice-web) — the call interface. The desktop app bundles it;
  it can also be served as a static site.
- [**sidevoice-voice**](https://github.com/sidevoice/sidevoice-voice) — the call on your device: turns, transcription,
  speech and interruption.
- [**sidevoice-engine**](https://github.com/sidevoice/sidevoice-engine) — the speech models, local and from providers,
  as a Rust crate and a WebAssembly package.

## Where your voice goes

- Your device talks to your machine directly. On your private network, the pairing code carries the machine's
  addresses, and the desktop app asks before it connects without encryption. A page served over HTTPS can only reach
  a machine that is on HTTPS too. From outside your network, you need an HTTPS address of your own for the machine
  (a reverse proxy, say); a relay that does this for you is still being built.
- Transcription and speech can run locally — in the browser or in the desktop app — so your audio stays on your own
  devices. Or use your own key with a provider (ElevenLabs or OpenAI for transcription, ElevenLabs for the voice); the
  key is kept on the device you call from: in the system's keychain by the app, unencrypted by a browser.

## Contributing

Issues and pull requests are welcome in every repository. Each README says how to build and test it; its
`AGENTS.md` holds the rules for code and docs, for people and coding agents alike. Please report security issues
privately by email to [contact@sidevoice.ai](mailto:contact@sidevoice.ai), not in a public issue.

## Licence

The code is under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). Bundled third-party
components keep their own licences, listed in `THIRD_PARTY_NOTICES.md` where a repository has them.
The Sidevoice name and logo are trademarks: forks are welcome under their own name (each repository's
`TRADEMARKS.md`).
