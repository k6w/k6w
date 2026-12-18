<p align="center">
  <img src="assets/banner.png" alt="selective banner" width="100%" />
</p>

<h1 align="center">drwn</h1>

<p align="center">
  building agent systems and developer tools.<br>
  also native apps, terminals and the odd game.
</p>

<p align="center">
  <a href="mailto:notdrwn@riseup.net"><kbd>&nbsp;email&nbsp;</kbd></a>&nbsp;
  <a href="https://discord.com/users/551320403826704385"><kbd>&nbsp;discord&nbsp;</kbd></a>&nbsp;
  <a href="https://github.com/selective-org"><kbd>&nbsp;selective&nbsp;</kbd></a>
</p>

> [!TIP]
> **open to freelance work.** agent systems, developer tools, native apps. i run [selective](https://github.com/selective-org), an independent software label with 1,500+ licenses sold.

## now

<h3><a href="https://github.com/k6w/baton">baton</a> · run your coding agents as one team, from one terminal</h3>

claude code, codex, opencode and gemini plan, build and review together. each agent works in its own git worktree, every change is tested and then reviewed by an agent from a different vendor, and only then is it merged into your branch. free, mit licensed, no server.

```sh
npm install -g batonsh    # or: brew install k6w/tap/baton
baton demo                # a simulated team, no tokens spent
```

<a href="https://github.com/k6w/baton">
  <img src="https://raw.githubusercontent.com/k6w/baton/main/docs/assets/demo.gif" alt="a baton run: a lead agent splits a task, four workers from different vendors build it, and their changes are reviewed and merged" width="100%" />
</a>

<details>
<summary>how a run works</summary>

```mermaid
flowchart LR
  you([you]) --> lead[lead agent<br/>plans the work]
  lead --> c[claude code]
  lead --> x[codex]
  lead --> g[gemini]
  c --> t{tests pass?}
  x --> t
  g --> t
  t --> r[review by an agent<br/>from another vendor]
  r --> m([merged into<br/>your branch])
```

</details>

## featured

<table>
  <tr>
    <td colspan="2">
      <h3><a href="https://github.com/k6w/wayterm">wayterm</a></h3>
      open-source terminal with ssh, sftp, git and a database client in one window. for macos, windows and linux.
      <br><br>
      <img src="https://img.shields.io/badge/tauri-0d0d0d?style=flat-square&logo=tauri&logoColor=white" alt="tauri" /> <img src="https://img.shields.io/badge/rust-0d0d0d?style=flat-square&logo=rust&logoColor=white" alt="rust" /> <img src="https://img.shields.io/badge/typescript-0d0d0d?style=flat-square&logo=typescript&logoColor=white" alt="typescript" />
      <br><br>
      <a href="https://github.com/k6w/wayterm"><img src="https://raw.githubusercontent.com/k6w/wayterm/master/.github/assets/screenshots/showcase.png" alt="wayterm with split panes, a git panel and a database client" width="100%" /></a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/k6w/lume">lume</a></h3>
      native macos 26 clipboard manager built for liquid glass.
      <br><br>
      <img src="https://img.shields.io/badge/swift-0d0d0d?style=flat-square&logo=swift&logoColor=white" alt="swift" /> <img src="https://img.shields.io/badge/swiftui-0d0d0d?style=flat-square&logo=swift&logoColor=white" alt="swiftui" />
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/k6w/ssh-mcp-server">ssh-mcp-server</a></h3>
      mcp server that gives ai agents ssh access: 32 tools for commands, files, services and docker.
      <br><br>
      <img src="https://img.shields.io/badge/typescript-0d0d0d?style=flat-square&logo=typescript&logoColor=white" alt="typescript" /> <img src="https://img.shields.io/badge/mcp-0d0d0d?style=flat-square&logo=modelcontextprotocol&logoColor=white" alt="mcp" />
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/k6w/veyra">veyra</a></h3>
      a programming language written in rust.
      <br><br>
      <img src="https://img.shields.io/badge/rust-0d0d0d?style=flat-square&logo=rust&logoColor=white" alt="rust" />
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/k6w/claude-manager">claude-manager</a></h3>
      cli for managing multiple claude code accounts, with oauth and usage tracking.
      <br><br>
      <img src="https://img.shields.io/badge/typescript-0d0d0d?style=flat-square&logo=typescript&logoColor=white" alt="typescript" />
    </td>
  </tr>
</table>

## everything else

<details>
<summary><b>agent and developer tools</b></summary>

- [trace](https://github.com/k6w/trace) · har file viewer: drop in a .har, read your network as a timeline
- [polytool](https://github.com/k6w/polytool) · one cli, 26 everyday utilities: images, video, audio, pdf, ocr, qr and more
- [zed-blurred-macos](https://github.com/k6w/zed-blurred-macos) · 50 macos-inspired themes for the zed editor, from solid to fully translucent
- [apple-hig-scraper](https://github.com/k6w/apple-hig-scraper) · scraper for the apple human interface guidelines that keeps the official hierarchy
- [vps-manager](https://github.com/k6w/vps-manager) · terminal manager for ubuntu servers: nginx domains and ssl with certbot
- [online-ide-backend](https://github.com/k6w/online-ide-backend) · multi-language backend for remote code execution
- [homebrew-tap](https://github.com/k6w/homebrew-tap) · homebrew formulae for baton

</details>

<details>
<summary><b>apps</b></summary>

- [margin](https://github.com/k6w/margin) · private, offline-first markdown studio with an editorial reading view
- [lucid](https://github.com/k6w/lucid) · deblur photos in the browser: wiener, richardson-lucy and tikhonov deconvolution
- [duo-lid](https://github.com/k6w/duo-lid) · native macos lid animations for macbook, built with swiftui, screencapturekit and metal
- [mlx-ai-app](https://github.com/k6w/mlx-ai-app) · native macos menu-bar controller for local mlx language models
- [seekr-app](https://github.com/k6w/seekr-app) · desktop file search with fuzzy matching
- [url-compiler](https://github.com/k6w/url-compiler) · stateless url shortener: every link carries its whole destination, no database
- [p2p-transfer-app](https://github.com/k6w/p2p-transfer-app) · peer-to-peer file transfer between browsers over webrtc, nothing stored on a server
- [vaultic](https://github.com/k6w/vaultic) · browser extension pairing totp 2fa with disposable email behind an encrypted vault
- [roblox-account-manager](https://github.com/k6w/roblox-account-manager) · browser extension for switching between roblox accounts

</details>

<details>
<summary><b>languages and data</b></summary>

- [nex-lang](https://github.com/k6w/nex-lang) · human-readable data serialization language for config files and data exchange
- [ro-dexify-api](https://github.com/k6w/ro-dexify-api) · romanian dictionary aggregator api with eight providers behind one typed schema
- [neverlose-development](https://github.com/k6w/neverlose-development) · luacats type definitions for the neverlose lua api, with full autocomplete

</details>

<details>
<summary><b>security and intelligence</b></summary>

- [vantage](https://github.com/k6w/vantage) · real-time cs2 player intelligence: steam, faceit and leetify merged into one report
- [subscan](https://github.com/k6w/subscan) · self-hosted subdomain intelligence: ct logs, passive dns, web archives and dns probing
- [mangosint](https://github.com/k6w/mangosint) · modular, privacy-preserving osint cli framework

</details>

<details>
<summary><b>games and experiments</b></summary>

- [ascii-arcade](https://github.com/k6w/ascii-arcade) · terminal arcade of classic ascii games, written in rust with ratatui
- [kw80watch](https://github.com/k6w/kw80watch) · reverse-engineering workspace for the kw80 smartwatch
- [quicksort-visualizer](https://github.com/k6w/quicksort-visualizer) · interactive step-by-step quicksort visualizer
- [learning-hub](https://github.com/k6w/learning-hub) · interactive site for exploring learning techniques
- [pcparts](https://github.com/k6w/pcparts) · c++ console app that reports your pc's hardware
- also: two co-op roblox party games, fart rafts and wind-up crew: toy factory (luau, rojo, blender)

</details>

## stack

<p align="center">
  <img src="https://img.shields.io/badge/typescript-0d0d0d?style=for-the-badge&logo=typescript&logoColor=white" alt="typescript" height="28" />
  <img src="https://img.shields.io/badge/rust-0d0d0d?style=for-the-badge&logo=rust&logoColor=white" alt="rust" height="28" />
  <img src="https://img.shields.io/badge/swift-0d0d0d?style=for-the-badge&logo=swift&logoColor=white" alt="swift" height="28" />
  <img src="https://img.shields.io/badge/python-0d0d0d?style=for-the-badge&logo=python&logoColor=white" alt="python" height="28" />
  <img src="https://img.shields.io/badge/lua-0d0d0d?style=for-the-badge&logo=lua&logoColor=white" alt="lua" height="28" />
  <img src="https://img.shields.io/badge/c%2B%2B-0d0d0d?style=for-the-badge&logo=cplusplus&logoColor=white" alt="c++" height="28" />
  <img src="https://img.shields.io/badge/next.js-0d0d0d?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="next.js" height="28" />
  <img src="https://img.shields.io/badge/react-0d0d0d?style=for-the-badge&logo=react&logoColor=white" alt="react" height="28" />
  <br>
  <img src="https://img.shields.io/badge/tauri-0d0d0d?style=for-the-badge&logo=tauri&logoColor=white" alt="tauri" height="28" />
  <img src="https://img.shields.io/badge/swiftui-0d0d0d?style=for-the-badge&logo=swift&logoColor=white" alt="swiftui" height="28" />
  <img src="https://img.shields.io/badge/node.js-0d0d0d?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="node.js" height="28" />
  <img src="https://img.shields.io/badge/bun-0d0d0d?style=for-the-badge&logo=bun&logoColor=white" alt="bun" height="28" />
  <img src="https://img.shields.io/badge/postgresql-0d0d0d?style=for-the-badge&logo=postgresql&logoColor=white" alt="postgresql" height="28" />
  <img src="https://img.shields.io/badge/sqlite-0d0d0d?style=for-the-badge&logo=sqlite&logoColor=white" alt="sqlite" height="28" />
  <img src="https://img.shields.io/badge/docker-0d0d0d?style=for-the-badge&logo=docker&logoColor=white" alt="docker" height="28" />
  <img src="https://img.shields.io/badge/cloudflare%20workers-0d0d0d?style=for-the-badge&logo=cloudflareworkers&logoColor=white" alt="cloudflare workers" height="28" />
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/k6w/k6w/output/snake.svg#gh-dark-mode-only" alt="contribution graph snake animation" width="100%" />
</p>
