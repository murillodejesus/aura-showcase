<details>
<summary>🇧🇷 <strong>Ler este Case Study em Português (PT-BR)</strong> — clique para expandir</summary>

<br />

## ✦ Aura `v3.2.0` — Ilha Dinâmica, Visão de Tela ao Vivo & Servidor MCP para Windows (Case Study & Arquitetura)

Este repositório é o **showcase público de arquitetura, segurança e produto** da **Aura (`v1.0.0`)** — uma **Ilha Dinâmica nativa para Windows 10/11 e Agente Pessoal Inteligente estilo Jarvis**, construída em **Electron 34 (Chromium GPU 32-bit), React 19, TypeScript, Tailwind CSS v4, Framer Motion, Sidecar Nativo Persistente em C# (.NET / WinRT / CoreAudio / Win32), Gemini 4 Hydrogen (`@google/genai`) + Ollama Local, Windows DPAPI, Vitest e NSIS**.

🌐 **Simulador Interativo ao Vivo & Vitrine (GitHub Pages):** https://murillodejesus.github.io/aura-showcase/?lang=pt

> 🔒 **Por que este repositório não contém o código-fonte completo?**  
> A Aura (`aura-local`) é um software desktop pessoal instalado e em evolução contínua no Windows; o repositório principal permanece privado. Este showcase apresenta um **simulador interativo funcional da Ilha Aura direto no navegador**, além da arquitetura detalhada, decisões de engenharia nativa no Windows, blindagem de privacidade/segurança e integração híbrida de IA.

### Destaques de Engenharia da `v1.0.0`
- **✦ Geometria Zero-Flicker em `y = 0` & 3 Núcleos Vivos (`Aura Core`):** janela translúcida de 32 bits colada no topo do monitor com orelhas côncavas (`NotchEars`), *click-through* cirúrgico por frame (`setIgnoreMouseEvents(true, { forward: true })`), suspensão automática para **`0%` de uso de GPU/CPU** em jogos/vídeos tela cheia (`visibilitychange`) e troca instantânea entre **Orbe Prisma** (plasma Canvas 60 FPS), **Visor Jarvis** (anéis HUD) e **Linha Neural**.
- **🎵 Spotify & Mídia Nativa WinRT GSMTC + Letras Ao Vivo:** controla Spotify, YouTube e Apple Music diretamente pela sessão nativa do Windows (zero chave de API paga), extraindo a paleta dominante da capa para tingir o fundo da Ilha com letras sincronizadas (`lrclib`).
- **🖥 Sidecar Persistente C# (`< 5 ms` JSON-RPC) & Telemetria RTX:** compilado via `csc.exe` nativo do Windows (sem exigir 6 GB de compiladores C++/Rust), lê CPU, RAM e **GPU NVIDIA RTX (`%`, `°C` e `VRAM` via `nvidia-smi`)**, foca ou encerra janelas ativas, organiza a pasta *Downloads* sem sobrescrever arquivos e controla brilho interno (`WMI`), monitores externos (`DDC/CI`) e áudio/microfone (`CoreAudio`).
- **🧠 Cérebro IA Híbrido em 3 Camadas ("Jarvis"):**
  1. **Gemini 4 Hydrogen (`@google/genai`):** *Function Calling* multi-etapas encadeado em 10+ skills do Windows com **0% de consumo da VRAM local**.
  2. **Ollama Local (`127.0.0.1:11434` • `qwen2.5:3b`):** fallback automático offline.
  3. **Roteador Reflexo `< 10 ms`:** executa comandos diretos de mídia, brilho, som, água e lembretes instantaneamente mesmo sem internet.
- **🎙 Ditado Universal no Cursor (`Ctrl+Shift+Space`) & Visão com Guarda Bancária:** transcrição via `gemini-transcribe-1` injetada direto no cursor de qualquer app via Win32 `SendInput` Unicode (sem sujar a área de transferência) + leitura de tela sob demanda que **bloqueia automaticamente janelas de banco, login, 2FA, `.env` e cofres de senha**.
- **📦 Instalador NSIS `.exe`, Cofre DPAPI & API Loopback p/ Agentes:** chaves criptografadas em disco via **Windows DPAPI** (`safeStorage`), servidor `127.0.0.1:47831` REST/SSE autenticado (`timingSafeEqual`) para **Antigravity, Claude Code, Cursor e Codex**, tour guiado de 4 etapas (*"Me mostra como"*), updater com verificação **SHA-256** e **18 testes automatizados no Vitest**.

### 🗺️ Roadmap Aura 2.0 (`v1.2.0` → `v2.0 "Full Jarvis"`)
- **✅ Fase 7 (`v1.2.0` — Concluída) — Visual Vivo 2.0, Spotify Imersivo, Som Tátil & OSD:** saudação contextual ao iniciar, `Aura Core` seguindo o mouse a 60 FPS nos 3 estilos, som tátil WebAudio (*"puf/pop"*), Spotify com cor profunda e **letra sincronizada ao vivo na ilha fechada**, karaokê lado a lado, slider `Fechar sozinho` (`1s–10s`, padrão `2s`), troca de abas no scroll, `Ctrl+clique`, `Ctrl+P`, modo tracinho em tela maximizada, reordenação de páginas e pílulas OSD (Volume, Brilho `Ctrl+Alt+↑/↓`, Caps/Num Lock, Bateria, Wi-Fi e Miniatura de Print) + **22 testes Vitest**.
- **✅ Fase 8 (`v1.4.1` — Concluída) — "Aura Jarvis Pilot", Auto-Updater 1-Clique & Spotify Não-Bloqueante:** catálogo vivo de 100% dos apps instalados no Windows, motor duplo (**`System.Windows.Automation`** + **Gemini 4 Vision Computer-Use** via Win32 `SendInput`), HUD passo a passo na Ilha, confirmação em **1 clique** apenas para ações sensíveis (mensagens, exclusões), Kill-Switch **`Esc`**, Auto-Updater silencioso NSIS (`/S`) com **SHA-256**, ponte GSMTC do Spotify **não-bloqueante** via `ThreadPool` + fallback pelo título da janela do `Spotify.exe` + indicador visual na aba `Mídia`, capas **WebP/iTunes CDN** + letras em 4 estágios (`lrclib` + `lyrics.ovh`) e **28 testes Vitest**.
- **✅ Fase 9 (`v1.6.0` — Concluída) — Hub Multi-IA, Hooks de Coding Agents & WhatsApp Desktop Oficial:** cofre DPAPI expandido (Gemini 4, Claude, OpenAI, OpenRouter, Ollama `:11434` e LM Studio `:1234`) com seletor inline na Ilha, instalador 1-clique de hooks com prévia de diff, backup automático e **Permitir / Negar na Ilha** (**Antigravity, Claude Code, Cursor, Codex e Gemini CLI**), mini-abas **GitHub / Vercel**, integração segura com o **WhatsApp Desktop oficial instalado** via **WinRT `UserNotificationListener` + UI Automation do Jarvis Pilot** (zero risco de banimento) e **32 testes Vitest**.
- **✅ Fase 10 (`v1.8.0` — Concluída) — Ilha 2.5 Responsiva, Estante 3-em-1, Google Agenda `.ics` & Gravador de Atalhos:** largura elástica por aba (`410px`–`650px`), novo **Painel 3-em-1** (Meu PC + Foco + Agentes & Agenda), **Estante 3-em-1** (Drag-Out nativo via `webContents.startDrag`, histórico RAM de 12 `Ctrl+C` com bloqueio em janelas sensíveis e Radar de Prints), **Google Agenda `.ics`** (DPAPI) com contagem regressiva 10 min antes na ilha fechada, **Tradutor rápido `文A`**, presets `5'/10'/15'/25'/45'/60'` no Foco, **Central Aura 2.0** (cards de formato da ilha, Posição Esq/Centro/Dir, Tema, Volume + pasta de sons, Efeitos do `AuraCore` e **Gravador Visual de Atalhos**) e **35 testes Vitest**.
- **✅ Fase 11 (`v2.0.0` — Concluída — "Full Jarvis") — Voz Pro, Auto-Ducking, Snippets, Reuniões Locais & Jarvis Chrome/Web Natural:** Auto-Ducking inteligente via CoreAudio (reduz/silencia o áudio do Windows enquanto você fala e restaura ao terminar), Modo Mãos-Livres, dicionário fonético + snippets por voz (*"meu github"*, *"minha assinatura"*), estatísticas 100% locais (`Palavras`, `Tempo ganho`, `WPM`, `Top Apps`), gravador/resumidor local de reuniões sem bot na call com checklist `+ Tarefa` em 1 clique, roteador natural offline do Jarvis (*"abrir X no Chrome"*, *"pesquisar Y no Chrome"*, domínios automáticos `https://`) e **39 testes Vitest**.
- **✅ Fase 12 (`v2.1.1` — Concluída — "Ultron-Grade Jarvis Pilot") — Voz Unificada, Pilot DSL Multi-Passos (Ollama + Nuvem), UIA `Web-First` & Duplo Kill-Switch:** roteamento inteligente que executa comandos *"Aura..."* / *"Jarvis..."* falados direto no Ditado (`Ctrl+Shift+Space`) + novo atalho global dedicado **`Ctrl+Alt+Space`** para o Jarvis por Voz, motor **Pilot DSL linha-a-linha + `Open-First`** com `gemini-helium` / `gemini-3.5-flash-lite` (`thinking_level: minimal`) e failover rápido para Ollama local (`qwen2.5:3b`), foco Win32 via `AttachThreadInput`, inspeção UIA `Web-First` com `CacheRequest`, reuso de abas abertas e bloqueio `IsPassword`, movimento suave do cursor (`GlideCursor`), parada imediata ao pressionar `Esc` **ou mexer o mouse > 48px**, filtro anti-vazamento `redactScreenText` e painel **Diagnóstico ao Vivo**.
- **✅ Fase 13 (`v2.2.0` — Concluída) — Voz Neural Ultra-Natural PT-BR (`Edge TTS` + Trim + Cache `0 ms` + Timbres WebAudio) & Mira Visual Flutuante do Cursor Pilot:** motor neural gratuito `msedge-tts` com vozes brasileiras naturais (`Thalita Multilingual`, `Antônio Jarvis`, `Francisca`), corte automático de silêncio (`trim`), cache LRU `0 ms` para frases curtas, timbres WebAudio (`Natural Limpa`, `Jarvis Sutil`, `Ultron Metálico`) com prévia ao vivo na Central Aura, janela transparente click-through (`PilotCursorOverlayView`) com colchetes neon no elemento alvo, onda de clique e chip de progresso (oculta em `0%` GPU em repouso) e **48 testes Vitest**.
- **✅ Fase 14 (`v2.3.0` — Concluída) — WinRT OCR 100% Offline, Rotinas 1-Comando & Permissões Aprendidas (`Sempre Permitir`):** motor OCR nativo do Windows (`Windows.Media.Ocr.OcrEngine`) integrado direto no sidecar C# com fallback automático no Jarvis Pilot para clicar em textos de PDFs/Canvas/jogos (0 bytes enviados à nuvem + guarda contra `senha`/`pin`/`cvv`), **Rotinas & Macros Multi-Apps** (*Modo Trabalho*, *Modo Estudo*, *Modo Jogo* editáveis por voz ou 1 clique na Ilha), regras **Sempre Permitir** revogáveis para Jarvis Pilot e Coding Agents e **52 testes Vitest**.
- **✅ Fase 15 (`v2.4.0` — Concluída) — App Tracker Privado, Morning Briefing Falado & Contexto Automático da Janela Ativa:** rastreador local de tempo por aplicativo com detecção Win32 de ociosidade (`GetLastInputInfo`, pausa após 2 min e **nunca salva títulos de janela**), **Morning Briefing Falado** em 1 clique ou voz (*"Aura, resumo do dia"*) narrado com voz neural PT-BR, **Contexto Automático da Janela Ativa** (*"explica esse erro"*, *"resuma esta tela"* com guarda bancária automática) e **56 testes Vitest**.
- **✅ Fase 16 (`v3.0.0` — Concluída — "Live Jarvis") — Conversa Viva Full-Duplex (`gemini-live-1` WebRTC), Protocolos Conversacionais & Startup Zero-Mouse:** modo **🎙 Live** contínuo via **Gemini Live API (`v1beta` WebRTC)** com **tokens efêmeros emitidos no processo principal DPAPI** (chave nunca exposta ao renderer), cancelamento de eco, interrupção natural (*barge-in*) + palavras de parada (*"para"*, *"cancela"*, *"silêncio"*), filtro automático de microfones virtuais, acionamento de ferramentas do Windows ao vivo sem travar a voz, **Protocolos Conversacionais em 2 estágios** (*Protocolo Manhã*, *Estudo*, *Trabalho*, *Jogo* — configuráveis direto na Ilha com clima, agenda, tarefas e abertura automática de Voz Viva), **Protocolo ao Ligar o PC**, auto-start silencioso do Ollama e **59 testes Vitest**.
- **✅ Fase 17 (`v3.1.0` — Concluída — "Antigravity Local") — Agente Local de Arquivos, Terminal em Segundo Plano, Cliente MCP Nativo & Live Voice Pro:** **Per-Monitor DPI Awareness v2** + digitação Unicode cadenciada (sem repetição no Win11), **Modo Espera nativo ("Só com Aura")** + troca dinâmica para Modo Livre por voz/Ilha, encerramento nativo por voz (`end_live_conversation`), raciocínio aprimorado (`thinking_level: low/medium`), **Agente de Arquivos e Terminal** com aprovação em 1 clique na Ilha + bloqueio automático de `.env`/segredos/comandos destrutivos + tarefas em segundo plano sem travar a voz, **Cliente MCP (Model Context Protocol stdio JSON-RPC 2.0)**, voz unificada **Gemini Kore**, clima aberto **Open-Meteo** e **64 testes Vitest**.
- **✅ Fase 18 (`v3.2.0` — Concluída — "Freefall Edition") — Visão de Tela ao Vivo 1 FPS, Mascaração Visual de Senhas, Borda Luminosa & Servidor MCP Próprio da Aura:** streaming visual `change-gated` (`<48 KiB` JPEG via WebRTC DataChannel `input.video.append` com botão **`👁️ Tela`** e comando de voz `toggle_live_screen_vision`), **mascaração visual nativa de campos `IsPassword`** com tarja preta direto no bitmap C# + escopo por janela ativa, **Borda Luminosa click-through (`0%` GPU em repouso)**, **Servidor MCP próprio (`aura-mcp-server.mjs`)** para Antigravity/Claude Code/Cursor/Codex controlarem o Windows via Loopback API DPAPI, liberação automática de teclas modificadoras (`release_modifiers`) ao abortar e **67 testes Vitest**.

---

</details>

# ✦ Aura `v3.2.0` — Windows Dynamic Island, Live Screen Vision & MCP Server (Architecture & Live Showcase)

![Version](https://img.shields.io/badge/version-v3.2.0-22d3ee?style=for-the-badge&labelColor=060b18)
![Electron + React 19](https://img.shields.io/badge/Electron%2034-React%2019%20%2B%20TS-38bdf8?style=for-the-badge&logo=electron&logoColor=white)
![Native Bridge](https://img.shields.io/badge/Native%20Sidecar-C%23%20WinRT%20%2B%20CoreAudio-a855f7?style=for-the-badge&logo=dotnet)
![Hybrid AI](https://img.shields.io/badge/Jarvis%20AI-Gemini%204%20%2B%20Ollama-4285F4?style=for-the-badge&logo=google)
![Windows Installer](https://img.shields.io/badge/Windows%2010%2F11-NSIS%20x64%20SHA--256-10b981?style=for-the-badge&logo=windows)

Public product showcase, architecture case study, and **interactive browser simulator** for **Aura (`v1.0.0`)** — a native **Windows 10/11 Dynamic Island & Hybrid Personal Jarvis Agent** built with **Electron 34 (32-bit GPU compositing), React 19, TypeScript, Tailwind CSS v4, Framer Motion, a persistent C# (.NET / WinRT / CoreAudio / Win32) native sidecar, Google Gemini 4 (`@google/genai`) + local Ollama fallback, Windows DPAPI encryption, Vitest, and NSIS**.

🌐 **Live Interactive Island Simulator & Showcase (GitHub Pages):** https://murillodejesus.github.io/aura-showcase/  
💚 **Companion Engineering Case Study (MyPocket PWA):** https://github.com/murillodejesus/mypocket-showcase

> 🔒 **Repository Note:** Aura (`aura-local`) is an active personal desktop application installed daily on Windows, so its production repository remains private. This showcase provides a **live interactive Aura Dynamic Island simulator in the browser**, along with system architecture diagrams, native Windows interop patterns, and local-first security engineering.

---

## 🖥️ Obsidian & Aurora Glass Modules (100% Demo Mode)

<p align="center">
  <table>
    <tr>
      <td align="center"><strong>✦ Top-Docked Notch &amp; 3 Aura Cores</strong></td>
      <td align="center"><strong>🎵 WinRT Spotify &amp; Synced Lyrics</strong></td>
      <td align="center"><strong>🖥 RTX Telemetry &amp; DDC/CI Sliders</strong></td>
    </tr>
    <tr>
      <td><img src="site/screenshots/island-cores.svg" alt="Top-Docked Concave Notch and 3 Live Aura Cores" width="260" /></td>
      <td><img src="site/screenshots/spotify-media.svg" alt="Adaptive Album Palette and Synced Lyrics" width="260" /></td>
      <td><img src="site/screenshots/pc-telemetry.svg" alt="NVIDIA RTX Telemetry and WMI DDC/CI Sliders" width="260" /></td>
    </tr>
    <tr>
      <td align="center"><strong>🧠 3-Tier Hybrid Jarvis Brain</strong></td>
      <td align="center"><strong>⏱ Natural Reminders &amp; Dropzone</strong></td>
      <td align="center"><strong>🔌 Central Studio &amp; Agent API</strong></td>
    </tr>
    <tr>
      <td><img src="site/screenshots/jarvis-agent.svg" alt="3-Tier Hybrid Jarvis AI and Cursor Dictation" width="260" /></td>
      <td><img src="site/screenshots/routine-shelf.svg" alt="Natural Reminders, Pomodoro and Persistent Shelf" width="260" /></td>
      <td><img src="site/screenshots/central-api.svg" alt="Central Aura Studio and Loopback Agent API" width="260" /></td>
    </tr>
  </table>
</p>

*(Test the **live interactive Aura Dynamic Island** with 60 FPS Canvas orb, adaptive Spotify colors, brightness sliders, Pomodoro timer, and compositional Jarvis commands directly on [GitHub Pages](https://murillodejesus.github.io/aura-showcase/#island-stage).)*

---

## ✨ Engineering Highlights (`v0.1.0` → `v1.0.0`)

- **✦ Zero-Flicker 32-Bit Island & Surgical Click-Through:** Instead of resizing an OS window on hover (which triggers Windows DWM border flicker) or settling for 1-bit color-key transparency, Aura keeps a frameless Chromium GPU stage docked at `y = 0` with concave `NotchEars` and toggles `setIgnoreMouseEvents(ignore, { forward: true })` per frame — automatically pausing its 60 FPS Canvas loop (`0%` idle GPU/CPU) whenever fullscreen games or videos run.
- **⚡ Persistent `< 5 ms` C# / WinRT / CoreAudio Sidecar:** Compiled using Windows' built-in `.NET Framework 4.8` `csc.exe` (zero 6 GB Visual Studio C++ or Rust build dependency) and unpacked to `app.asar.unpacked`. Communicates via newline-delimited JSON-RPC over `stdio` for WinRT `GSMTC` media sessions, `nvidia-smi` RTX GPU metrics, internal `WMI` + external monitor `DDC/CI` brightness, `CoreAudio` volume/mic mute, and Win32 `SendInput` Unicode cursor dictation.
- **🧠 3-Tier Hybrid Jarvis Orchestration:**
  1. **Cloud Compositional Tier (`gemini-4-hydrogen` via `@google/genai`):** Multi-step function calling across 10+ desktop skills with **0% local GPU VRAM footprint**, paired with `gemini-transcribe-1` STT and `gemini-3.8-flash-lite-tts`.
  2. **Local Offline Tier (`Ollama` • `qwen2.5:3b`):** Automatic local LLM fallback on `127.0.0.1:11434`.
  3. **Deterministic Reflex Router (`< 10 ms`):** Instant regex/intent execution for media, brightness, volume, hydration, and reminders even completely offline.
- **🛡️ Local-First DPAPI Vault & Screen Vision Privacy Guard:** Secrets are encrypted on disk with Windows **DPAPI** (`safeStorage`). Screen vision runs strictly on explicit user command and passes through `inspectScreenPrivacyGuard()`, blocking capture whenever foreground window titles match banking, PIX, password vaults (`1Password`, `Bitwarden`, `KeePass`), 2FA/login pages, or `.env` files.
- **🔌 Loopback Coding-Agent Bridge & SHA-256 NSIS Installer:** Local REST + SSE server bound exclusively to `127.0.0.1:47831` (`crypto.timingSafeEqual` Bearer auth) lets **Antigravity, Claude Code, Cursor, and webhooks** trigger live Island notifications. Packaged as `Aura-Setup-1.0.0-x64.exe` with multi-DPI `.ico`, 4-step interactive onboarding tour, `--hidden` login autostart, SHA-256 release verification, and **18 automated Vitest tests**.

---

## 🏗️ System Architecture (`v1.0.0`)

```mermaid
flowchart TB
    subgraph UI["Chromium 32-Bit GPU Desktop Layer (React 19 + Tailwind v4 + Framer Motion)"]
        Island["Aura Island (Top Bezel y = 0)<br/>Concave NotchEars • Click-Through (forward: true)<br/>3 Live Aura Cores (60 FPS Canvas / HUD / Neural)"]
        Central["Central Aura Studio<br/>Appearance • AI Studio • Skills • 4-Step Tour"]
        Tray["System Tray & Global Shortcuts<br/>(Alt+Space • Ctrl+Shift+Space Dictation)"]
    end

    subgraph Main["Electron Main Process (TypeScript)"]
        IPC["Typed ContextBridge IPC & Transactional WorkspaceStore"]
        Vault["Windows DPAPI Secret Vault (safeStorage)<br/>+ Screen Privacy Guard & Secret Redactor"]
        Loopback["Loopback Agent API (127.0.0.1:47831)<br/>REST + SSE • timingSafeEqual Bearer Auth"]
        Updater["SemVer + SHA-256 Release Verifier"]
    end

    subgraph Brain["3-Tier Hybrid Jarvis Engine"]
        Reflex["Tier 3: Deterministic Reflex Router (< 10 ms)"]
        Gemini["Tier 1: Google Gemini 4 Hydrogen (@google/genai)<br/>Compositional Tool Calling • Transcribe-1 • TTS"]
        Ollama["Tier 2: Local Ollama Fallback (127.0.0.1:11434 • qwen2.5:3b)"]
    end

    subgraph Native["Persistent C# Native Sidecar (aura-win-bridge.exe • < 5 ms JSON-RPC)"]
        GSMTC["WinRT GSMTC Media<br/>Spotify/YouTube + Cover Palette"]
        Telemetry["Hardware & Processes<br/>CPU • RAM • NVIDIA RTX GPU + Downloads"]
        DisplayAudio["WMI + DDC/CI Brightness<br/>& CoreAudio Master/Mic"]
        SendInput["Win32 SendInput Unicode<br/>Universal Cursor Dictation"]
    end

    Island <--> IPC
    Central <--> IPC
    Tray <--> IPC
    Loopback <--> IPC
    IPC <--> Vault
    IPC <--> Updater
    IPC <--> Reflex
    Reflex --> Gemini
    Gemini -.->|"Offline Fallback"| Ollama
    IPC <-->|"stdio JSON-RPC"| Native
    Brain --> IPC
```

---

## 🛠️ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Desktop Shell & UI** | `Electron 34` · `React 19` · `TypeScript 5.7` · `Tailwind CSS v4` · `Framer Motion 12` · `HTML5 Canvas 60 FPS` |
| **Windows Native Interop** | `C# (.NET Framework 4.8 csc.exe)` · `WinRT GSMTC` · `Win32 P/Invoke (DDC/CI, SendInput, Fullscreen)` · `WMI` · `CoreAudio` · `nvidia-smi` |
| **Hybrid AI & Voice** | `@google/genai` (`gemini-4-hydrogen`, `gemini-transcribe-1`, `gemini-3.8-flash-lite-tts`) · `Ollama (qwen2.5:3b)` · `<10ms Reflex Router` |
| **Security & Local API** | `Windows DPAPI (safeStorage)` · `Screen Vision Privacy Guard` · `127.0.0.1 REST + SSE` · `crypto.timingSafeEqual` · `SHA-256 Checksums` |
| **Packaging & Quality** | `electron-builder (NSIS x64)` · `Multi-DPI .ico Generator` · `Vitest (18 Unit Tests)` · `GitHub Actions` · `GitHub Pages` |

---

## 🗺️ Aura 2.0 Roadmap (`v1.2.0` → `v2.0 "Full Jarvis"`)

- **✅ Phase 7 (`v1.2.0` — Shipped) — Living Visuals 2.0, Immersive Spotify, Tactile Audio & OSD:** Contextual startup greeting, 60 FPS global mouse tracking across all 3 `Aura Core` styles, organic WebAudio *"puf/pop"* foley, Spotify deep cover tinting with **live synced lyrics inside the collapsed notch** and side-by-side karaoke mode, configurable `Auto-close` slider (`1s–10s`, default `2s`), mouse-wheel tab switching, `Ctrl+Click` instant collapse, `Ctrl+P` pin, page reordering, slim maximized-window bar, system OSD pills (Volume, Brightness `Ctrl+Alt+↑/↓`, Caps/Num Lock, Battery, Wi-Fi, Screenshot thumbnail), and **22 Vitest unit tests**.
- **✅ Phase 8 (`v1.4.1` — Shipped) — Semi-Autonomous "Aura Jarvis Pilot", 1-Click Auto-Updater & Non-Blocking Spotify Bridge:** Full Windows installed-app indexer, dual action engine (**native `System.Windows.Automation` UI tree** + **Gemini 4 Vision Computer-Use** via Win32 `SendInput`), live step-by-step Island HUD, **1-click Island confirmation** for sensitive actions, **`Esc` Kill-Switch**, background SHA-256 silent NSIS (`/S`) auto-updater, **non-blocking `ThreadPool` Spotify GSMTC thumbnail loader** + `Spotify.exe` window-title fallback + live `Mídia` indicator dot, **WebP/iTunes CDN** Spotify artwork + 4-stage lyrics (`lrclib` + `lyrics.ovh`), and **28 Vitest unit tests**.
- **✅ Phase 9 (`v1.6.0` — Shipped) — Multi-AI Vault, 1-Click Coding Agent Hooks & Safe Official WhatsApp Desktop:** Expanded DPAPI vault (Gemini 4, Anthropic Claude, OpenAI, OpenRouter, Ollama `:11434`, LM Studio `:1234`) with inline Island provider switcher, 1-click hook installer with redacted diff preview, automatic backup & **Allow / Deny on the Island** (**Antigravity, Claude Code, Cursor, Codex & Gemini CLI**), **GitHub & Vercel** mini-tabs, **official WhatsApp Desktop integration** via **WinRT `UserNotificationListener` + Phase 8 UI Automation** (zero ban risk), and **32 Vitest unit tests**.
- **✅ Phase 10 (`v1.8.0` — Shipped) — Responsive Dynamic Island 2.5, 3-in-1 Shelf, Google Calendar `.ics` & Visual Shortcut Recorder:** Per-page elastic widths (`410px`–`650px`), new **3-in-1 Dashboard** (PC + Focus + Agents & Agenda), **3-in-1 Shelf** (native `webContents.startDrag` Drag-Out, 12-item RAM clipboard with sensitive-window guard & local Screenshots radar), **Google Calendar `.ics`** (DPAPI) with 10-min pre-meeting countdown on collapsed notch, quick **`文A` translator**, `5'/10'/15'/25'/45'/60'` Focus presets, **Central Aura 2.0** (Island style cards, Left/Center/Right position, Theme, Sound Volume + custom folder, `AuraCore` work effects & **Visual Global Shortcut Recorder**), and **35 Vitest unit tests**.
- **✅ Phase 11 (`v2.0.0` — Shipped — "Full Jarvis") — Voice Pro, CoreAudio Auto-Ducking, Snippets, Local Meetings & Natural Chrome/Web Jarvis:** Intelligent CoreAudio Auto-Ducking (ducks/mutes PC audio while speaking and restores on stop), Hands-Free mode, custom phonetic dictionary & spoken snippets, 100% local dictation analytics (`Words`, `Minutes Saved`, `WPM`, `Top Apps`), bot-free local meeting recorder & summarizer with 1-click `+ Task` checklist, offline natural Chrome/web reflex commands (*"abrir X no Chrome"*, *"pesquisar Y no Chrome"*, automatic `https://` domains), and **39 Vitest unit tests**.
- **✅ Phase 12 (`v2.1.1` — Shipped — "Ultron-Grade Jarvis Pilot") — Unified Voice Intent Routing, Multi-Step Pilot DSL (Ollama + Cloud), Web-First UIA & Dual Kill-Switch:** Unified voice router executing *"Aura..."* / *"Jarvis..."* commands spoken inside Cursor Dictation (`Ctrl+Shift+Space`) plus dedicated **`Ctrl+Alt+Space`** Jarvis Voice hotkey, compact 1-line-per-action **Pilot DSL + `Open-First`** (`gemini-helium` / `gemini-3.5-flash-lite` minimal thinking + 8s failover to local Ollama `qwen2.5:3b`), `AttachThreadInput` foreground focus, `Web-First` `CacheRequest` UIA with tab reuse & `IsPassword` block, smooth arc `GlideCursor`, dual kill-switch (`Esc` **or `>48px` mouse move**), Luhn/JWT/OTP `redactScreenText()`, and 1-click **Live AI Diagnostics**.
- **✅ Phase 13 (`v2.2.0` — Shipped) — Ultra-Natural PT-BR Neural Voice (`Edge TTS` + Silence Trim + `0ms` LRU Cache + WebAudio FX) & Floating Pilot Target Overlay:** Free `msedge-tts` neural voice studio (`Thalita Multilingual`, `Antonio Jarvis`, `Francisca`), automatic WebAudio silence trimming, `0ms` LRU cache for frequent short replies, selectable acoustic timbres (`Natural`, `Jarvis`, `Ultron`), live voice preview in Central Aura, click-through transparent `PilotCursorOverlayView` drawing neon target-lock brackets, click ripples, and floating step chips (hidden at `0%` idle GPU), and **48 Vitest unit tests**.
- **✅ Phase 14 (`v2.3.0` — Shipped) — 100% Offline WinRT OCR, 1-Command Multi-App Routines & Learned Permissions (`Always Allow`):** Native Windows `Windows.Media.Ocr.OcrEngine` compiled into the C# sidecar as an automatic Jarvis Pilot fallback for clicking text inside PDFs/Canvas/games (zero cloud data + password/PIN/CVV secret guard), customizable **1-Command Routines** (*Work Mode*, *Study Mode*, *Game Mode* via voice or 1-click Island pills), revocable **Always Allow** rules for Jarvis Pilot & Coding Agents, and **52 Vitest unit tests**.
- **✅ Phase 15 (`v2.4.0` — Shipped) — Private App Tracker, Spoken Morning Briefing & Smart Auto-Screen Context:** Local-only foreground app time tracker with Win32 `GetLastInputInfo` idle pausing (`≥2 min`, **never stores window titles**), 1-click or voice **Spoken Morning Briefing** (*"Aura, resumo do dia"*) narrated via Edge Neural PT-BR TTS, **Smart Auto-Screen Context** (*"explica esse erro"*, *"resuma esta tela"* with automatic banking/password guard), and **56 Vitest unit tests**.
- **✅ Phase 16 (`v3.0.0` — Shipped — "Live Jarvis") — Full-Duplex Live Voice (`gemini-live-1` WebRTC), Conversational Protocols & Zero-Mouse Startup:** Continuous **🎙 Live** voice mode powered by **Gemini Live API (`v1beta` WebRTC)** with **ephemeral tokens minted inside the DPAPI Main Process** (API key never exposed to renderer), hardware echo cancellation, natural barge-in + instant stop words, virtual microphone filter, real-time Windows tool calling over WebRTC DataChannel, **2-Stage Conversational Protocols** (*Morning*, *Study*, *Work*, *Game* — editable inline on the Island with live weather, calendar, tasks & auto Live Voice), optional **Zero-Mouse Startup Protocol**, silent local Ollama auto-start, and **59 Vitest unit tests**.
- **✅ Phase 17 (`v3.1.0` — Shipped — "Antigravity Local") — Local File & Background Terminal Agent, Native MCP Client & Upgraded Live Voice:** **Per-Monitor DPI Awareness v2** + cadenced Win11 Unicode typing, native **"Aura" Wake-Word Standby** + live Free-mode toggle over WebRTC DataChannel, native voice close tool (`end_live_conversation`), upgraded reasoning (`thinking_level: low/medium`), **Local File & Terminal Agent** with 1-click Island approval + automatic `.env`/secret & destructive-command guards + non-blocking background jobs, **Zero-Dependency stdio JSON-RPC 2.0 MCP Client**, unified **Gemini Kore** voice, open **Open-Meteo** weather, and **64 Vitest unit tests**.
- **✅ Phase 18 (`v3.2.0` — Shipped — "Freefall Edition") — 1 FPS Live Screen Vision, Visual Password Masking, Screen Glow Border & Built-in Aura MCP Server:** Change-gated 1 FPS visual streaming (`<48 KiB` JPEG over WebRTC DataChannel `input.video.append` via **`👁️ Tela`** button or `toggle_live_screen_vision`), native C# **visual `IsPassword` black-box redaction** directly on captured bitmaps + active-window scope, **click-through neon Screen Glow Border (`0%` idle GPU)**, **built-in Aura MCP Server (`aura-mcp-server.mjs`)** letting Antigravity/Claude Code/Cursor/Codex control Windows safely via DPAPI Loopback API, automatic `release_modifiers` on abort, and **67 Vitest unit tests**.

---

Built by **[Murillo de Jesus](https://github.com/murillodejesus)** • *Learn by Practice!*
