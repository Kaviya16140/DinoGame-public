# DINO RUN × Rex, the Sassy AI DJ

**Author:** Kaviya Selvaraj ([@Kaviya16140](https://github.com/Kaviya16140))  
**Teammates:** Claude (Anthropic, via Claude Code) · Antigravity  
**Course:** PSAM 5600 B: Small Devices & LLM (Fall 2026)  
**Institution:** Parsons School of Design / The New School  
**Previous report:** [first README](FIRST_README.md) (hardware build + game engine)

![Raspberry Pi](https://img.shields.io/badge/Edge-Raspberry%20Pi%203B%2B-C51A4A?logo=raspberry-pi&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)
![LLM](https://img.shields.io/badge/LLM-Qwen%203.5%204B-black)
![Ollama](https://img.shields.io/badge/Runtime-Ollama%200.34-white)
![Oracle Cloud](https://img.shields.io/badge/Cloud-Oracle%20Always--Free%20ARM64-F80000?logo=oracle&logoColor=white)

---

## Table of Contents
1. [What's New in This Report](#whats-new-in-this-report)
2. [Demo Videos](#demo-videos)
3. [Progress Checklist](#progress-checklist)
4. [How I Use the LLM](#how-i-use-the-llm)
5. [LLM Job 1: Rex's Roasts](#llm-job-1-rexs-roasts)
6. [LLM Job 2: Rhythm Waves](#llm-job-2-rhythm-waves)
7. [Which LLM and Why](#which-llm-and-why)
8. [System Architecture](#system-architecture)
9. [Parts List](#parts-list)
10. [3D Printed Enclosure](#3d-printed-enclosure)
11. [Secure Connection Setup (Pi → Cloud LLM)](#secure-connection-setup-pi--cloud-llm)
12. [What the Player Sees](#what-the-player-sees)
13. [Phase 6: The Sound Experiment (Dropped)](#phase-6-the-sound-experiment-dropped)
14. [Phase 7: Arcade Sounds with a Buzzer](#phase-7-arcade-sounds-with-a-buzzer)
15. [Phase 8: Arcade Polish](#phase-8-arcade-polish)
16. [Testing & Results](#testing--results)
17. [Challenges & What I Learned](#challenges--what-i-learned)
18. [Project Files](#project-files)
19. [How to Reproduce](#how-to-reproduce)
20. [Time & Token Usage](#time--token-usage)
21. [Team](#team)
22. [Credits & Acknowledgements](#credits--acknowledgements)
23. [License](#license)

---

## What's New in This Report

In the first report the game ran on the Raspberry Pi and the LLM sat on a cloud server, but **the two were not connected yet**. Now they are, and the LLM plays two roles in the game:

> 🎤 **Rex roasts you.** When you crash, a dinosaur DJ named Rex uses a large language model to roast you — based on your score and what you crashed into — live on the 0.96" OLED screen.
>
> 🎶 **Rex designs the level.** While you play, Rex uses the LLM to compose the next "wave" of obstacles like a beat pattern — gentle when you're struggling, chaotic when you're on fire.
>
> 🔊 **Arcade sounds.** A tiny buzzer plays an original arcade-style title tune, a 3-2-1-GO! countdown, a "bloop!" on every jump, a wobbly power-down when you crash, and a sparkly jingle when you beat your best.
>
> 🕹️ **A real arcade machine.** It lives in a [3D printed cabinet](#3d-printed-enclosure), starts by itself when plugged in (desert title card with a dancing dino), works without Wi-Fi, and shuts down safely when you hold the button for 5 seconds.

The project concept, **"Rex, the Sassy AI Rhythm DJ"**, planned three jobs:

| # | Job | Status |
|---|---|---|
| 1 | **Sassy commentary** – LLM roasts the player on the game-over screen | ✅ Working |
| 2 | **Rhythm waves** – LLM designs obstacle patterns like `[JUMP, REST, DUCK, JUMP]` that adapt to the player | ✅ Working |
| 3 | **Music & sound effects** | ✅ Working — arcade-style effects on a simple buzzer ([Phase 7](#phase-7-arcade-sounds-with-a-buzzer)), after the DFPlayer Mini module turned out faulty ([Phase 6](#phase-6-the-sound-experiment-dropped)) |

---

## Demo Videos

Recorded on the real arcade: Raspberry Pi 3B+, 0.96" OLED, and the arcade button. Click a picture to play the video.

| 1. Rex's AI roasts | 2. AI rhythm waves in play |
| :---: | :---: |
| [![Rex's AI roasts demo](media/rex_roasts_thumb.jpg)](media/rex_roasts_demo.mp4) | [![AI rhythm waves demo](media/rex_ai_waves_thumb.jpg)](media/rex_ai_waves_demo.mp4) |
| *Crash → "Rex is thinking" → a fresh roast from Qwen each time, e.g. "Oof! You tripped on a cactus? That's your only high score."* (3 min 45 s) | *Playing with Rex's waves — note the **`AI`** label in the top-left corner — then a crash at 278: "You think you can dodge cacti without playing the game?"* (1 min 2 s) |
| 📹 [Watch (MP4)](media/rex_roasts_demo.mp4) | 📹 [Watch (MP4)](media/rex_ai_waves_demo.mp4) |

> The MP4s are compressed 720p copies so they play in any browser and stay under GitHub's 100 MB file limit.

---

## Progress Checklist

| Phase | Goal | Status |
|---|---|---|
| 0 | **Safety backup** of the original game on the Pi *and* the Mac | ✅ Done |
| 1 | **Passwordless SSH** from Mac → Pi using an SSH key | ✅ Done |
| 2 | **Measure LLM speed** on the cloud server | ✅ Done (~2 s per roast) |
| 3 | **Secure, auto-starting tunnel** from Pi → cloud LLM | ✅ Done |
| 4 | **Rex's AI roasts** on the game-over screen | ✅ Done & tested on the OLED |
| 5 | **AI rhythm waves** (LLM-designed, adaptive obstacle patterns) | ✅ Done & played |
| 6 | **DFPlayer Mini sound** (music loop + sound effects) | ❌ Attempted, dropped — module did not power up/play |
| 7 | **Buzzer sound effects** (jump, crash, high score) | ✅ Done & played |
| 8 | **Arcade polish:** auto-start at boot, safe shutdown, desert title card, 3-2-1-GO! countdown | ✅ Done & tested |
| 9 | **3D printed enclosure** | ✅ Printed by Valentine Ye |

---

## How I Use the LLM

### The idea
A small device like the Raspberry Pi is great at **real-time physical things** (reading a button, drawing frames on a screen), but it is too weak to run a language model itself. So the work is split:

- **The Pi = the body.** It runs the game, the button, and the screen.
- **The LLM in the cloud = the personality and the level designer.** It writes Rex's lines and composes obstacle waves.

### The golden rule: the game never waits for the AI
An LLM takes **2–8 seconds** to answer. A game draws a new frame every few milliseconds. If the game ever stopped to wait, it would freeze. So:

| | When the LLM is asked | How the game avoids waiting |
|---|---|---|
| **Roasts** | Only on the **game-over screen** — a natural pause | Background thread + "Rex is thinking..." animation + 10 s timeout → built-in roast |
| **Waves** | **During play**, for the *next* wave, while you play the current one | Background thread; if the AI wave isn't ready in time, a random wave plays instead |

In both cases there is a **non-AI fallback**, so the arcade works even with no Wi-Fi or with the server off.

### Treating LLM output as untrusted
LLMs are unpredictable — they ignore length limits, add emojis, or answer in the wrong format. **Every reply is checked in code before the game uses it.** Roasts are cleaned and trimmed; waves are validated move-by-move and rejected if anything is wrong.

---

## LLM Job 1: Rex's Roasts

### What the LLM is told (the prompt)
Every crash sends two messages to the model:

**System message** (Rex's personality and rules — the same every time):
> You are Rex, a sassy dinosaur DJ in a tiny arcade runner game. The player just crashed. Roast them in ONE punchy line of at most 50 characters. Playful, not cruel. A good score is 300 or more. No emojis, no hashtags, no quotes.

**User message** (the game data — changes every crash):
> Score: 87. I crashed into a cactus (should have jumped).

or

> Score: 412. I crashed into a flying pterodactyl (should have ducked).

So the roast is **context-aware**: it knows *how well* you played (score) and *what mistake* you made (jumped vs. ducked).

> 💡 I ask the model for **50** characters even though the screen fits about **60**. LLMs often go over a length limit, so asking for less leaves a safety margin.

### The request settings
The Pi sends this JSON to Ollama's `/api/chat` endpoint:

```json
{
  "model": "qwen3.5:4b",
  "stream": false,
  "think": false,
  "keep_alive": "30m",
  "options": { "num_predict": 30, "temperature": 0.9 },
  "messages": [ { "role": "system", "content": "..." },
                { "role": "user",   "content": "Score: 87. I crashed into a cactus (should have jumped)." } ]
}
```

| Setting | What it does | Why I chose it |
|---|---|---|
| `"stream": false` | Return the whole answer at once | The OLED shows the full line at once, so streaming word-by-word isn't needed |
| `"think": false` | Turn off Qwen's hidden "thinking" step | Thinking makes answers much slower; a one-line joke doesn't need reasoning |
| `"keep_alive": "30m"` | Keep the model loaded in memory for 30 min | Avoids the slow ~11 s "cold start" between games |
| `num_predict: 30` | Stop after ~30 tokens | A roast is short; this caps the time and length |
| `temperature: 0.9` | Higher creativity/randomness | So Rex doesn't repeat the same joke every time |

### Cleaning every reply
1. Keep **only the first line** (Qwen sometimes adds extra lines).
2. Replace curly quotes/dashes and **remove emojis** and any characters the tiny OLED font can't draw.
3. Remove surrounding quote marks.
4. If it's **longer than 60 characters**, cut it at the last whole word and add `...`.
5. **Word-wrap by real pixel width** onto at most 3 lines (the OLED font is proportional — a "W" is wider than an "i" — so counting characters isn't enough).

### Fallback roasts
If the LLM is **slow (more than 10 seconds)**, **unreachable** (no Wi-Fi, tunnel down, server off), or returns **empty/garbage**, Rex shows a random line from **12 built-in roasts** — some specific to cacti, some to birds, some generic:
- *"Cactus 1, you 0. The plants are winning."*
- *"Hold to DUCK, darling. It's not a suggestion."*
- *"Even the meteor is embarrassed for you."*

### Step by step in the code (`dino_game.py`)
1. The collision check sets the game to `GAMEOVER`; the game remembers your **score** and **what you hit** (`CACTUS` or `BIRD`).
2. `show_game_over()` calls `start_roast()`, which launches a **background thread** that sends the prompt.
3. The screen keeps redrawing ~20 times a second, showing **"Rex is thinking..."** with animated dots.
4. When the reply arrives, `clean_roast()` tidies it and `wrap_to_screen()` fits it onto 3 lines.
5. No good reply within **10 seconds** → `fallback_roast()` picks a built-in line.
6. The player **taps to retry** (if they were holding the button to duck when they crashed, they must release and tap again — so a held button doesn't skip the roast).

---

## LLM Job 2: Rhythm Waves

### The idea
Originally every obstacle was chosen at random (a coin flip: cactus or bird?). Now obstacles come in **waves of 8 beats**, like a little song, and **Rex composes them**:

```
JUMP   REST   DUCK   JUMP   JUMP   REST   DUCK   JUMP
 🌵     ...     🐦     🌵     🌵     ...     🐦     🌵
```

| Move | In the game |
|---|---|
| `JUMP` | A cactus — tap to jump over it |
| `DUCK` | A bird — hold to duck under it |
| `REST` | An empty beat — 60 extra pixels of open ground, a breather |

### Rex reads the player's mood
Before asking the LLM, the game decides how the player is doing, using the **current score** and the **last 3 final scores**:

| Mood | When | Instruction added to the prompt |
|---|---|---|
| **easy** | Score under 150 **and** recent games averaged under 150 (or it's the first game) | "The player is struggling. Make it EASY: mostly JUMP, plenty of REST, at most one DUCK." |
| **groove** | In between | "Make a fun groove: mix JUMP and DUCK with a few REST beats." |
| **chaos** | Score 300 or more | "The player is on fire. Make it CHAOTIC: at most one REST, lots of quick JUMP/DUCK switches." |

### The prompt
**System message:**
> You are Rex, a DJ dinosaur who designs obstacle waves for a one-button runner game. Moves: JUMP = a cactus to jump over, DUCK = a bird to duck under, REST = an empty beat. Reply only with JSON like {"wave": ["JUMP", "REST", ...]} containing exactly 8 moves.

**User message** (example):
> Score so far: 200. Recent final scores: [180, 220, 150]. Make a fun groove: mix JUMP and DUCK with a few REST beats.

### Structured output: forcing the LLM's answer shape
For waves, I used Ollama's **`format`** option with a **JSON schema**. This makes the model's answer fit a fixed shape — a list of words that can only be `JUMP`, `DUCK` or `REST`:

```json
"format": {
  "type": "object",
  "properties": { "wave": { "type": "array",
                            "items": { "type": "string", "enum": ["JUMP", "DUCK", "REST"] } } },
  "required": ["wave"]
}
```

Settings: `"think": false`, `"stream": false`, `num_predict: 80`, `temperature: 0.8`.

### Validating the wave (the garbage filter)
Even with a schema, the game double-checks every wave in `validate_wave()`. A wave is **rejected** if:
- it isn't valid JSON, or isn't a list,
- it has fewer than 4 or more than 12 moves,
- any move is not `JUMP`, `DUCK` or `REST` (e.g. `"FLY"`),
- it has fewer than 2 real obstacles (e.g. all `REST`).

A rejected wave is simply ignored and a **random wave** is used instead.

### Never waiting: the "plan ahead" design
1. Each game starts with a **bird-free warm-up wave** (random), like the original game where birds only appeared after score 50. At the same moment, the game asks Rex to design the next wave in a **background thread**.
2. When a wave runs out, `pick_next_wave()` checks: **is Rex's wave ready?**
   - **Yes** → play it, and immediately ask Rex for the one after.
   - **No** → play a **random wave right away**, and keep waiting for Rex's — it will be used next time.
3. On game over, any half-designed wave is thrown away (it was designed for the old score).

The top-left corner of the screen shows where the current wave came from: **`AI`** = designed by Rex, **`--`** = random.

### Real waves Qwen designed (tested from the Pi)
| Player | Mood | Rex's wave | Time |
|---|---|---|---|
| Score 60, recent [40, 75, 90] | easy | `JUMP REST REST JUMP REST REST REST JUMP` | 7.5 s |
| Score 200, recent [180, 220, 150] | groove | `JUMP DUCK REST JUMP REST DUCK JUMP REST` | 7.6 s |
| Score 450, recent [380, 500, 410] | chaos | `JUMP DUCK JUMP DUCK JUMP REST DUCK JUMP` | 7.9 s |

And in my real play session, Rex designed these for me (I was struggling, so: **easy**):
```
Wave from Rex (easy): JUMP REST JUMP REST JUMP REST JUMP REST
Wave from Rex (easy): JUMP JUMP REST REST REST JUMP REST REST
```

---

## Which LLM and Why

| Detail | Value |
|---|---|
| **Model** | **Qwen 3.5 4B** (`qwen3.5:4b`) by Alibaba's Qwen team |
| **Size on disk** | 3.4 GB |
| **Format** | GGUF, quantized to `Q4_K_M` (4-bit weights, so it fits in memory and runs on CPU) |
| **Runtime** | [Ollama](https://ollama.com) 0.34.2 (serves the model through a local HTTP API) |
| **Hardware** | Oracle Cloud Always-Free VM: Ampere ARM64, 4 CPU cores, 24 GB RAM, **no GPU** |
| **Server OS** | Ubuntu 24.04 LTS |
| **API address** | `http://localhost:11434` — only reachable on the server itself |
| **Cost** | Free (self-hosted on the free tier, no paid API keys) |

**Why this model?**
- **Small enough** (4 billion parameters) to run fast on a CPU-only free server.
- **Good enough** at short, funny, instruction-following text — and at filling in structured JSON.
- **Self-hosted** → no per-request cost, no API key in the game, and player data never goes to a third-party AI company.
- Has a **"think" switch**, so I can turn off slow reasoning for quick replies.

**Why not run it on the Pi?** The Pi 3B+ has only 1 GB RAM — the 3.4 GB model would not even fit, and generating text on its CPU would take a very long time.

### Measured speed
| Request | Time | Note |
|---|---|---|
| Roast, cold start | **11.5 s** | 7.4 s of this is loading the model into memory |
| Roast, warm (on server) | **1.9 s** | Model already in memory |
| Roast, from the Pi through the tunnel | **~2–5 s** | Includes the Wi-Fi + internet trip |
| Wave (JSON), from the Pi | **~7.5 s** | Longer answer + structured-output overhead |
| Roast that has to wait behind a wave | **4.8–7.7 s** | The server answers one request at a time |

---

## System Architecture

```mermaid
flowchart LR
    subgraph Desk["🕹️ Arcade on my desk"]
        B["Arcade button<br/>GPIO 17"] --> P["Raspberry Pi 3B+<br/>dino_game.py"]
        P --> O["0.96 inch SH1106 OLED<br/>128x64, I2C 0x3C"]
        P --> Z["Buzzer<br/>GPIO 18"]
    end
    subgraph Cloud["☁️ Oracle Cloud (free tier)"]
        OL["Ollama<br/>localhost:11434"] --> Q[("Qwen 3.5 4B")]
    end
    P -- "roast request (game over)<br/>wave request (during play)<br/>inside an encrypted SSH tunnel" --> OL
```

In words:

```
[Button] → [Raspberry Pi: game] → [OLED screen] + [Buzzer]
                 │
                 │  asks localhost:11434 on the Pi...
                 │  • "roast this player"   (on game over)
                 │  • "design the next wave" (in the background while playing)
                 ▼
     🔒 encrypted SSH tunnel (ollama-tunnel service)
                 │
                 ▼
[Oracle Cloud server: Ollama → Qwen 3.5 4B]  (port 11434 is NOT open to the internet)
```

---

## Parts List

This is the final build. The DFPlayer Mini and speaker from the original plan are **not** in it ([here's why](#phase-6-the-sound-experiment-dropped)).

| Part | Details | Connection |
|---|---|---|
| **Raspberry Pi 3B+** | Runs the game, the button, the screen, and the buzzer | — |
| **SH1106 0.96" OLED** | 128×64, I2C address `0x3C` | VCC pin 1 · GND pin 6 · SDA pin 3 · SCL pin 5 |
| **Arcade button** | Tap = jump, hold = duck | GPIO 17 (pin 11) · GND (pin 9) |
| **Active buzzer, 2-leg** | All sound effects | `+` GPIO 18 (pin 12) · `-` GND (pin 14) |
| **Oracle Cloud server** | Runs Qwen 3.5 4B on Ollama for Rex's AI commentary | Encrypted SSH tunnel from the Pi |
| **3D printed case** | 2-part cabinet ([details below](#3d-printed-enclosure)) | — |

---

## 3D Printed Enclosure

The arcade lives in a **2-part snap-and-glue case**: a **front face shell** and a **rear base chassis**. The parts snap together on locator pins, then get glued shut, so no screws are needed.

**Claude made the 3D model** in Blender, using the Blender MCP connection.

- **Assembled size:** about **82 × 114 × 140 mm** (W × D × H), measured from the STL files.
- **Marquee:** "DINO RUN" across the top of the front shell.

| Part | Features | Download |
|---|---|---|
| **Front face shell** | "DINO RUN" marquee, angled screen window, button hole, grille slots | [arcade_front_shell.stl](hardware/arcade_front_shell.stl) |
| **Rear base chassis** | Slanted back with cooling louvers, power cable hole | [arcade_rear_base_chassis.stl](hardware/arcade_rear_base_chassis.stl) |

The first design was about 78 × 98 × 132 mm. It grew over several test versions, with thicker walls and a deeper rear. The DFPlayer stand and Pi corner posts were removed, and the power cable hole was made bigger. The files above are the final version.

Printed by **Valentine Ye** ([credits](#credits--acknowledgements)).

---

## Secure Connection Setup (Pi → Cloud LLM)

**Goal:** let the Pi talk to the LLM **without opening the LLM to the whole internet**. An open Ollama port could be found and abused by anyone.

### How it works
The game sends its request to `localhost:11434` **on the Pi**. An SSH tunnel quietly carries that request, encrypted, to `localhost:11434` **on the Oracle server**, where Ollama is listening. To the game, it looks like the LLM is running on the Pi itself.

### Setup steps
1. **Gave the Pi its own SSH key** (`~/.ssh/oracle_tunnel`) instead of reusing my laptop's key.
2. **Locked that key down on the server.** In the server's `~/.ssh/authorized_keys`, the Pi's key has these restrictions:
   ```
   restrict,port-forwarding,permitopen="localhost:11434",command="/bin/false" ssh-ed25519 AAAA... pi-dino-tunnel
   ```
   | Option | Meaning |
   |---|---|
   | `restrict` | Turn off everything by default (shell, file transfer, other forwards) |
   | `port-forwarding` | …then allow tunneling only |
   | `permitopen="localhost:11434"` | …and only to Ollama |
   | `command="/bin/false"` | Can't run any commands on the server |

   👉 **If someone stole the Pi, the key could only reach the LLM — not control the server.** I tested this: running a command with the key is refused.
3. **Verified the server's identity.** I checked that the server fingerprint the Pi saw matched the one my Mac already trusted (`SHA256:UExwqGw5…`), so the Pi isn't talking to an impostor.
4. **Made the tunnel automatic** with a systemd service, `/etc/systemd/system/ollama-tunnel.service`:
   ```ini
   [Unit]
   Description=SSH tunnel from Pi to Ollama on Oracle (localhost:11434)
   Wants=network-online.target
   After=network-online.target

   [Service]
   User=kaviya
   ExecStart=/usr/bin/ssh -N -o BatchMode=yes -o ExitOnForwardFailure=yes -o ServerAliveInterval=15 -o ServerAliveCountMax=3 -L 127.0.0.1:11434:localhost:11434 oracle
   Restart=always
   RestartSec=10

   [Install]
   WantedBy=multi-user.target
   ```
   - **Starts at boot** (`WantedBy=multi-user.target`, enabled with `systemctl enable --now`). Confirmed: after both reboots during this project, the tunnel came back on its own.
   - **Detects a dead connection** within ~45 s (`ServerAliveInterval=15` × `ServerAliveCountMax=3`).
   - **Restarts itself** 10 s after any drop (`Restart=always`). I used plain `ssh` + systemd instead of installing `autossh` — systemd already does the reconnecting.
   - Listens on **`127.0.0.1` only**, so other devices on my Wi-Fi can't use it either.

> 📝 **Correction to my first README:** it called this a "reverse tunnel". It is actually a **local port forward** (`ssh -L`): the Pi opens the connection *out* to the server and brings the server's port *back* to itself.

### Also set up: passwordless SSH from my Mac to the Pi
My Mac's SSH key was copied to the Pi with `ssh-copy-id`, and a shortcut was added to `~/.ssh/config`, so `ssh pi` logs straight in. This makes deploying new code quick: edit on the Mac → copy with `scp` → test on the Pi.

---

## What the Player Sees

**Plug in the Pi →** the game starts by itself on a **desert title card** (see [Phase 8](#phase-8-arcade-polish)) → tap → **3-2-1-GO!** → play.

**While playing:**
```
┌────────────────────────────┐
│AI   HI 0412  0187          │  ← "AI" = Rex designed this wave ("--" = random)
│                            │
│   🦖        🌵      🐦      │  ← obstacles arrive in Rex's beat pattern
│____________________________│
└────────────────────────────┘
```

**After a crash:**
```
┌────────────────────────────┐
│     GAME OVER  0087        │  ← score
├────────────────────────────┤
│ Rex is thinking...         │  ← while waiting (~2 s)
│                            │
│ HI 0087  TAP TO RETRY      │  ← high score + instructions
└────────────────────────────┘
          then ↓
┌────────────────────────────┐
│     GAME OVER  0087        │
├────────────────────────────┤
│ Oh yeah, you actually      │  ← roast, up to 3 lines
│ tried to out-run the sky?  │
│ HI 0412  TAP TO RETRY      │
└────────────────────────────┘
```
**Tap** → short jingle + **GET READY!** → **3-2-1-GO!** → play again. **Hold 5 s** → power-off sound → **BYE!** → safe shutdown.

Real screen captures from the OLED test (enlarged 4×):

| Crashed into a cactus, score 87 | Crashed into a bird, score 412 | LLM switched off on purpose |
|:---:|:---:|:---:|
| ![cactus roast](screenshots/rex_cactus.png) | ![bird roast](screenshots/rex_bird.png) | ![fallback roast](screenshots/rex_offline.png) |
| *"Nice try, you need to jump before you faceplant into a..."* (LLM, shortened) | *"Oh yeah, you actually tried to out-run the sky?"* (LLM) | *"Even the meteor is embarrassed for you."* (built-in fallback) |

---

## Phase 6: The Sound Experiment (Dropped)

The plan was to add a **DFPlayer Mini** MP3 module and a **3W 8Ω speaker**: a looping chiptune soundtrack, plus sound effects for crashes, score milestones, and a robot-voice "Rex has notes." when the roast appears. It didn't make it into the final build, which uses a simple buzzer instead ([Phase 7](#phase-7-arcade-sounds-with-a-buzzer)) — but the process was a useful lesson in **hardware debugging**.

### What was tried
- **Serial port enabled** on the Pi (`raspi-config`: serial hardware **on**, login shell over serial **off**). `/dev/serial0 → /dev/ttyS0` (mini UART on GPIO14 / pin 8), `enable_uart=1`; Bluetooth keeps the other UART (`ttyAMA0`).
- **Sounds generated from code** (`sounds/make_sounds.py`): a 13.7 s, 140 BPM chiptune loop (Am–F–C–G) built from square waves and noise drums, a crash "bwoooop", a milestone "ding-ding-DING", and Rex's line spoken with the macOS **Zarvox** robot voice. All normalized to 70% peak to avoid power dips.
- **MicroSD card prepared** on the Mac: FAT32, `mp3/0001.mp3` for music and `ADVERT/0001–0003.mp3` for effects (the DFPlayer's "advert" command pauses the music, plays the effect, then resumes), files copied in order, and `dot_clean` run to remove hidden macOS `._` files.

### How the problem was narrowed down
| Test | What it rules in/out | Result |
|---|---|---|
| Serial commands from the Pi (volume 12, then 25; play `mp3/0001`; adverts) | Checked every byte and checksum; pin 8 confirmed as `TXD1`; no other program using the port | ✅ Pi sent correct commands — but ❌ no sound |
| **IO_2 → GND standalone test** (makes the DFPlayer play by itself, **no Pi involved**) | Tests the module's power, SD card, and speaker on their own | ❌ No sound, no BUSY light |
| Pi power during tests (`vcgencmd get_throttled`) | Checks for brown-outs | ✅ `0x0` — no power problems on the Pi |

**Conclusion:** because the DFPlayer stayed silent *even when the Pi wasn't involved*, the fault was on the **DFPlayer side** (module, its power connection, or the speaker connection) — not in the code or the Pi's serial setup. Rather than spend more time on a likely dead module, **I dropped the DFPlayer** and kept the project focused on the LLM features. Sound came back later with a much simpler part: a buzzer.

---

## Phase 7: Arcade Sounds with a Buzzer

After the DFPlayer was dropped, I went for the simplest possible sound hardware: a **2-leg buzzer** wired straight to a GPIO pin.

### Wiring
| Buzzer leg | Pi pin |
|---|---|
| `+` | **pin 12** (GPIO 18) |
| `-` | **pin 14** (GND) |

> A 3-pin buzzer module (signal on pin 12, VCC on 3.3 V pin 17, GND on pin 14) stayed silent even though the Pi's signal was confirmed with `pinctrl` (GPIO 18 was switching ~50% high / ~50% low while a 440 Hz tone played). Swapping to a bare 2-leg buzzer worked straight away.

### Active or passive? A two-step test
| Test | What it does | Who beeps |
|---|---|---|
| 1. GPIO 18 fully **ON** for 1 s | Steady voltage, no signal | An **active** buzzer (it has its own built-in tone) |
| 2. **1000 Hz** signal for 1 s | Switches the pin on/off 1000×/s | A **passive** buzzer (it needs the Pi to make the tone) |

Mine beeped in **both** → it's an **active** buzzer: clean beeps when fully on, and buzzy "tones" when switched on and off at a set frequency.

### Finding the sound
1. **Option A — beep patterns** (gpiozero `Buzzer`): rhythm only, clean beeps.
2. **Option B — tones** (gpiozero `TonalBuzzer`): pitch, but buzzier on an active buzzer.
3. **Mix & match:** a beep-pattern jump + a "wind-down" crash + a tone jingle for high scores, plus a start-up tune.
4. **Final: arcade style.** Inspired by classic arcade games like Pac-Man — fast pitch sweeps, rapid arpeggios, wobbly "power-down" sounds — but **all original** (the real Pac-Man jingles are copyrighted music, so none of them are copied).

### The final sounds
| When | Sound | Length | Pitch |
|---|---|---|---|
| ⬆️ **Jump** | Quick rising **"bloop!"** sweep | 0.09 s | 350→1300 Hz |
| 💥 **Crash** | **Wobbly power-down** from high to low, then *bwomp-bwomp* | 1.9 s | 1500→110 Hz |
| 🏆 **New high score** (after the crash) | Sparkly 6-note climb, a trill at the top, and a final note | 0.8 s | 523–1568 Hz |

> In Phase 7 every round also started with a short "intro fanfare". In Phase 8 it was replaced by the longer **title tune** and the **3-2-1-GO! countdown** beeps (see below).

### How the code works
One gpiozero `PWMOutputDevice` on GPIO 18 does everything:
- `value = 1` → buzzer fully on → a **clean beep**
- `frequency = f` and `value = 0.5` → switched on/off `f` times a second → a **tone**

Each sound is a list of steps `(frequency, on_seconds, off_seconds)`, built with small helpers:

```python
SOUNDS = {
    "JUMP":  sweep(350, 1300, 0.09, 8),                               # rising "bloop!"
    "CRASH": wobble_down(1200, 180, 1.1) + rest(0.12)
             + sweep(220, 130, 0.12, 6) + rest(0.06) + sweep(200, 110, 0.22, 8) + rest(0.25),
    ...
}
```

- **Never lags the game:** a `SoundPlayer` plays sounds in a **background thread**. Calling `sounds.play("JUMP")` returns in **~0.1–0.2 ms** (measured on the Pi).
- **Priorities:** a sound can only cut off one of the same or lower priority. A jump **can't** cut off a crash sound or the countdown, but a crash **can** cut off anything.
- **High-score jingle** plays right after the crash sound — only when you **beat a previous best**, so not on the very first game.
- **Fails safe:** if the buzzer can't be set up, the game prints a message and runs silently.

---

## Phase 8: Arcade Polish

The last step was to make it behave like a **real arcade machine**: plug it in, play, hold a button to switch off.

### 1. Starts by itself at boot
A second systemd service, `/etc/systemd/system/dino-game.service`, runs the game whenever the Pi powers on:

```ini
[Unit]
Description=DINO RUN arcade game (Rex, the Sassy AI DJ)
# Only needs local files - no network, so it starts without Wi-Fi.
# Rex falls back to built-in roasts and random waves when Qwen is unreachable.
After=local-fs.target

[Service]
User=kaviya
WorkingDirectory=/home/kaviya
ExecStart=/usr/bin/python3 -u /home/kaviya/dino_game.py
Restart=always
RestartSec=3

[Install]
WantedBy=multi-user.target
```
- **No Wi-Fi needed:** it doesn't wait for the network. If the AI tunnel isn't up yet (or there's no Wi-Fi at all), Rex uses **built-in roasts** and **random waves** — and switches to the real LLM as soon as the tunnel connects.
- **Restarts itself** 3 seconds after any crash (`Restart=always`).

### 2. Safe shutdown with the button
Pulling the power while the Pi is running can corrupt its SD card. Now, on the **game-over screen**:
- **Tap** → play again
- **Hold 5 seconds** → the bottom line counts down **"POWER OFF IN 4… 3… 2… 1…"**, then 🔊 a **power-off sound** (three falling notes G–E–C and a slide down to a low hum, 1.2 s), then **"BYE!"**, and the Pi shuts down properly. Wait ~20 s — until the Pi's **green light goes dark**, plus 5 s — then unplug.

Shutting down normally needs an admin password, so one narrow rule (`/etc/sudoers.d/dino-shutdown`) lets the game run **only** this one command without a password:
```
kaviya ALL=(root) NOPASSWD: /usr/bin/systemctl poweroff
```
It was checked with `visudo -cf` before installing (a broken rule could lock you out of `sudo`). If the rule is ever missing, the game shows **"Can't shut down"** and goes back to the game-over screen instead of breaking.

| Holding the button | At 5 seconds |
|:---:|:---:|
| ![power off countdown](screenshots/shutdown_countdown.png) | ![BYE!](screenshots/shutdown_bye.png) |

### 3. Desert title card (once, at boot)
- Big bold **DINO GAME** (sized automatically to fit the 128×64 screen).
- The **same dino sprite as the game** dances in the middle: it **bobs and kicks its legs** in time, then does a **little hop** every 2 seconds, with a tiny ♪ note.
- A **desert**: full-width ground with sand speckles and **4 cacti** — the same cactus sprite as the game.
- A blinking **PRESS TO START**.
- 🔊 A **4.5-second title tune**: the high-score sparkle grown into four phrases (C, D, G, and a big C finish).
- **Tap** to skip straight to the countdown — the tune stops instantly.

| Dancing (bob) | Dancing (hop) |
|:---:|:---:|
| ![title card](screenshots/title_card.png) | ![title card hop](screenshots/title_card_hop.png) |

### 4. 3-2-1-GO! countdown (every round)
- Big **3 → 2 → 1** (0.7 s each) with a beep on each, then **GO!** with a higher beep.
- **A tap during the countdown is not a jump.** If the button is still held at "GO!", the game ignores it until it's released.
- **After a crash:** tap → the short sparkle jingle plays with **GET READY!** → countdown → play. (No title card on restarts.)

| Countdown | GO! | After a crash |
|:---:|:---:|:---:|
| ![3](screenshots/countdown_3.png) | ![GO!](screenshots/countdown_go.png) | ![GET READY!](screenshots/get_ready.png) |

### Code notes
- The dino and cactus drawings were moved into shared functions (`draw_dino()`, `draw_cactus()`) so the title card uses **exactly** the in-game sprites.
- The sound player got a `stop()` so a tap can silence the title tune.
- **Testing without the real hardware:** the running game service owns the OLED and GPIO pins, so `tests/title_test.py` runs the **real game code** with stand-ins — a fake screen that saves pictures (slowed to the real OLED's ~30 ms per frame), a fake buzzer that logs every note, and a scripted fake button.
- **Updating the game** without a password: copy the new file to the Pi, stop the running game, and systemd restarts it with the new code in 3 seconds.

---

## Testing & Results

| Test | How | Result |
|---|---|---|
| Passwordless SSH | `ssh -o BatchMode=yes pi` from the Mac | ✅ Logged in, no password |
| LLM speed | 3 timed requests on the server | ✅ 1.9 s warm, 11.5 s cold |
| Tunnel works | Pi asks `localhost:11434` for the model list | ✅ Ollama answered through the tunnel |
| Key is locked down | Pi tries to run `whoami` on the server | ✅ Refused |
| Tunnel auto-repair | Killed the tunnel on purpose | ✅ systemd restarted it, Ollama answered again |
| Tunnel after reboot | Rebooted the Pi twice (shutdown for wiring, serial-port change) | ✅ Came back on its own both times |
| Roast – cactus / bird | Fake crashes, scores 87 and 412 (`tests/rex_test.py`) | ✅ Roasts shown on OLED |
| Roast – LLM offline | Pointed the game at a closed port | ✅ Fallback roast shown instantly |
| Roast text cleanup | Emojis, curly quotes, a 2-line reply, a 100-character reply | ✅ All cleaned to one safe line ≤ 60 chars |
| Wave garbage filter | 8 sample answers (`tests/wave_test.py`) | ✅ 2 good ones accepted; 6 bad ones rejected ("FLY", plain text, too short, too long, all REST, wrong shape) |
| Wave moods | Easy / groove / chaos players | ✅ Clearly different patterns (see table above) |
| Game never waits | Wave ran out before Qwen answered | ✅ Random wave picked in 0.000 s; Rex's wave saved for next time |
| Waves – LLM offline | Closed port | ✅ Random waves, game keeps going |
| Roast behind a wave | Crash while Rex is designing a wave (×3) | ✅ Roasts arrived in 4.8–7.7 s (timeout raised from 8 s → 10 s for margin) |
| Real gameplay | Played on the arcade button | ✅ Roasts after crashes; `AI` waves during play |
| DFPlayer sound | Serial commands + standalone IO_2 test | ❌ No sound — dropped (see Phase 6) |
| Pi buzzer signal | Sampled GPIO 18 with `pinctrl` during a 440 Hz tone | ✅ Pin switching (14 high / 16 low samples) |
| Buzzer type | Steady-on test + 1000 Hz test | ✅ Beeped in both → active buzzer |
| Sounds never lag | Timed `sounds.play()` from the real game code | ✅ Returns in ~0.1–0.2 ms |
| Sound priorities | Jump fired while a higher-priority sound played | ✅ Ignored — the other sound kept playing |
| Listening test | All final sounds played on the buzzer through the game code | ✅ Approved |
| Auto-start | Rebooted the Pi | ✅ Game started by itself (service enabled + active) |
| Works without the LLM at boot | Game started before the tunnel was up | ✅ Fallback roast + random wave, no errors |
| Safe shutdown – tap vs hold | Fake button: 0.2 s tap, then a 5 s hold (`tests/shutdown_test.py`) | ✅ Tap = retry; hold = countdown → "BYE!" |
| Safe shutdown – no permission | Hold before the sudo rule was installed | ✅ "Can't shut down", back to the game-over screen |
| Shutdown permission | `sudo -n -l /usr/bin/systemctl poweroff` after install | ✅ Allowed (only that command) |
| Title tune skip | Tap 2 s into the tune (`tests/title_test.py`) | ✅ No tune notes after the tap |
| Countdown timing | Logged buzzer notes | ✅ Beeps 0.7 s apart, higher GO! beep |
| Countdown tap ≠ jump | Button held through 3-2-1-GO!, then released | ✅ Dino stayed on the ground, no jump sound |
| Restart flow | Crash → tap | ✅ Jingle + GET READY! → countdown → play |
| Power-off sound | `safe_shutdown()` with a fake buzzer and a fake shutdown command | ✅ Sound (1.2 s) → "BYE!" → shutdown, in that order |

Because I can't press the physical button remotely, the test scripts **fake crashes and button taps**, draw Rex's screen on the real OLED, and save a picture of each screen.

---

## Challenges & What I Learned

1. **LLMs don't always follow length rules.** I asked for under 60 characters; Qwen sometimes returned 61, 75, even 108. → *Lesson:* treat LLM output as untrusted input — **validate and trim it in code**, and ask for a shorter length than you really need.
2. **Structured output makes LLMs usable as game logic.** Free text is fine for jokes, but the game needs exact data for obstacle waves. Ollama's **`format` + JSON schema** made Qwen answer in a fixed shape — and a validator in code still double-checks it.
3. **The LLM is slower than the game.** A wave takes ~7.5 s to design, but at high speed a wave can be over in just a few seconds. → The game **plans ahead** and **never waits**: if Rex isn't ready, a random wave fills the gap and Rex's wave is used next.
4. **One model, one request at a time.** The server answers requests in a queue, so a roast can get stuck behind a wave request. → Measured the worst case (7.7 s) and raised the roast timeout to 10 s.
5. **Cold starts are slow.** The first request after idle took 11.5 s because the model had to load into memory. → `keep_alive: 30m` plus timeouts and fallbacks, so a cold start never blocks the player.
6. **"21 characters per line" isn't true for every font.** The Pi's default font (Pillow 11) is proportional. → Wrap text by **measured pixel width** instead of character count.
7. **Keeping a game responsive while waiting on AI.** A normal web request blocks until it finishes. → Run every LLM request in a **background thread** and keep drawing frames.
8. **Security vs. convenience.** Opening port 11434 would be easiest, but would expose the LLM to the internet. → An SSH tunnel with a **restricted key** gives the Pi access without exposing anything.
9. **Debug hardware by isolating parts.** For the DFPlayer, the standalone IO_2 test (no Pi involved) proved the problem was the module side, not my code — and helped me decide to cut the feature instead of guessing.
10. **Password prompts in tools.** Typing a password through Claude Code's `!` shell prompt didn't work; running those one-time commands in the normal macOS Terminal did.
11. **Small bug found along the way:** after crashing into a bird, the first cactus of the next game floated at bird height (its size wasn't reset). Fixed.
12. **Know your buzzer.** An *active* buzzer has a fixed built-in pitch; a *passive* one plays any pitch you send it. A simple "steady on" vs "1000 Hz" test tells them apart in 5 seconds.
13. **Sound must never block the game.** Even a 2-second sound would freeze the game if played directly. → A background sound thread plus **priorities** keeps the game smooth and stops a jump from cutting off more important sounds.
14. **An appliance needs an off switch.** A Pi with no power button can corrupt its SD card if unplugged while running. → A 5-second hold on the game-over screen does a proper shutdown, with a narrow `sudoers` rule so the game can run **only** `poweroff`.
15. **Tests need to match real speed.** My first title-screen test used a fake screen that drew frames instantly, so the game ran too fast and the dino crashed early — a false failure. Slowing the fake screen to the real OLED's ~30 ms per frame fixed the test.

---

## Project Files

All saved in `SDLLM/DinoGame/code/` (and also on the Pi and in `~/dino_arcade/` on my Mac):

| File | What it is |
|---|---|
| `dino_game.py` | **Final game:** AI roasts + AI rhythm waves + buzzer sounds + title card, countdown, auto-start and safe shutdown |
| `dino_game_phase8.py` | Snapshot of the final version |
| `dino_game_phase7.py` | Snapshot with buzzer sounds (before Phase 8) |
| `dino_game_phase5.py` | Snapshot with roasts + waves (before sound) |
| `dino_game_phase4.py` | Snapshot with roasts only |
| `dino_game_backup.py` | Original game before any AI changes |
| `hardware/arcade_front_shell.stl` | 3D print file: front face shell (in the GitHub repo) |
| `hardware/arcade_rear_base_chassis.stl` | 3D print file: rear base chassis (in the GitHub repo) |
| `pi_setup/ollama-tunnel.service` | The auto-starting tunnel service |
| `pi_setup/dino-game.service` | Starts the game at boot |
| `pi_setup/dino-shutdown.sudoers` | Lets the game run only `systemctl poweroff` |
| `tests/rex_test.py` | Fake-crash test that saves OLED screenshots |
| `tests/wave_test.py` | Wave garbage filter, real Qwen waves, and fallback tests |
| `tests/shutdown_test.py` | Tap vs 5-second hold on the game-over screen |
| `tests/title_test.py` | Title card, tune skip, countdown, and restart flow with stand-in hardware |
| `tests/screenshots/` | The screenshots shown above |
| `sound_experiment/make_sounds.py` | Phase 6 (dropped): generates the chiptune music, effects, and Rex's robot voice |
| `SETUP_NOTES.md` | Short technical notes & useful commands |

🔒 **Private SSH keys are intentionally not included** in any project folder or repository.

---

## How to Reproduce

**Software versions:** Raspberry Pi OS (Debian 13 "trixie", 64-bit) · Python 3.13.5 · `luma.oled` 3.16.0 · `gpiozero` 2.0.1 · Pillow 11.1.0 · Ollama 0.34.2 on Ubuntu 24.04

1. **Cloud:** install Ollama on the server and run `ollama pull qwen3.5:4b`. Keep Ollama bound to `127.0.0.1` (the default).
2. **Pi key:** on the Pi, `ssh-keygen -t ed25519 -f ~/.ssh/oracle_tunnel -N ""`, then add the public key to the server's `~/.ssh/authorized_keys` with the restrictions shown [above](#secure-connection-setup-pi--cloud-llm).
3. **Pi SSH config** (`~/.ssh/config` on the Pi):
   ```
   Host oracle
       HostName <server IP>
       User ubuntu
       IdentityFile ~/.ssh/oracle_tunnel
       IdentitiesOnly yes
   ```
4. **Tunnel service:** copy `ollama-tunnel.service` to `/etc/systemd/system/`, then:
   ```bash
   sudo systemctl daemon-reload
   sudo systemctl enable --now ollama-tunnel
   curl localhost:11434/api/tags      # should list qwen3.5:4b
   ```
5. **Buzzer (optional):** `+` leg → pin 12 (GPIO 18), `-` leg → pin 14 (GND). No extra installs — it uses gpiozero.
6. **Auto-start + safe shutdown:**
   ```bash
   sudo visudo -cf dino-shutdown.sudoers && sudo install -m 0440 -o root -g root dino-shutdown.sudoers /etc/sudoers.d/dino-shutdown
   sudo install -m 0644 dino-game.service /etc/systemd/system/dino-game.service
   sudo systemctl daemon-reload && sudo systemctl enable dino-game && sudo reboot
   ```
7. **Play:** after the reboot the title card appears by itself. Tap, wait for **GO!**, and watch the top-left corner switch from `--` to `AI` as Rex's waves arrive.

---

## Time & Token Usage

Measured from the log of the main Claude Code session (the game, AI, and sound work), as of 5 November 2026 (model: Claude Opus 5.5).

| Measure | Amount |
|---|---|
| **Time in this Claude Code session** | About **4.5 hours**, across 4 days (26, 27, 30 October and 5 November) |
| **Requests to Claude** | 256 |
| **Total tokens** | About **53.4 million** |
| Re-read from cache | 52.1 million |
| New input | 1.05 million |
| Output written by Claude | 267,000 |

Most of the total is cached re-reading: each request sends the conversation so far again, so the same text gets counted many times.

These numbers **only cover that one session**. They leave out the 3D modeling in Blender, the hardware build and wiring, printing, any work in Antigravity, and the tokens Qwen uses while the game runs.

---

## Team

- **Kaviya Selvaraj** ([@Kaviya16140](https://github.com/Kaviya16140))
- **Claude** (Anthropic, via Claude Code)
- **Antigravity**

---

## Credits & Acknowledgements

Thank you to **Valentine Ye** ([@yeeeruiy7724-cmyk](https://github.com/yeeeruiy7724-cmyk)) for 3D printing the enclosure.

---

## License

This project is open source under the [MIT License](LICENSE). Copyright (c) 2026 Kaviya Selvaraj.
