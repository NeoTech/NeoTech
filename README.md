# NeoTech

**Security solutions architect and DevSecOps tech lead by day. Contraptioneer and maker by night.**
I build automation-first platforms for places with strict rules, and write Rust for machines that cut metal, desktops that need taming, and coding agents that need supervision.

## At a glance

```rust
let neotech = Engineer {
    based_in:   "Sweden",
    runs:       "Roughedge Machineworks",
    shipping:   "since 1999, from PHP sites to regulated platforms",
    been:       ["founder", "CTO", "code coach", "platform engineer"],
    led:        "teams of up to 18 engineers",
    industries: ["finance", "e-commerce", "media", "healthcare"],

    writes:     ["Rust", "Go", "TypeScript", "Python", "Bash"],
    operates:   ["Kubernetes", "Terraform", "Ansible", "GitOps"],
    deploys_to: ["AWS", "Azure", "OpenStack", "on-prem"],
    secures:    ["ISO 27001", "SOC 2", "GDPR", "PCI"],
    runs_ai:    ["local models on DGX Spark", "AWS Bedrock", "agents"],

    off_hours:  ["CNC", "CAD/CAM", "lasers"],
    speaks:     ["Swedish", "English"],
};
```

## Rust projects

Four things keep me busy: the workshop, the electronics bench, the coding agents, and everything around the desk.

### ⚙️ In the workshop: CamCraft

[![Stars](https://img.shields.io/github/stars/NeoTech/Camcraft?style=flat)](https://github.com/NeoTech/Camcraft)
[![Release](https://img.shields.io/github/v/release/NeoTech/Camcraft)](https://github.com/NeoTech/Camcraft/releases/latest)

<a href="https://www.camcraft.cc/"><img src="https://raw.githubusercontent.com/NeoTech/Camcraft/main/screenshot.png" alt="CamCraft with a part held in a vise in the 3D viewport" width="720"></a>

**[CamCraft](https://github.com/NeoTech/Camcraft)** is a clean-room CAM system for CNC mills and lathes: 3D model in, G-code out. It covers 2D and 3D milling, drilling, multi-axis work and turning, with post processors for Fanuc, Haas, Heidenhain, LinuxCNC and more.

Every toolpath is checked against the part, stock and fixtures before it can be posted. It is pre-1.0, so dry-run before you cut metal.

[Website](https://www.camcraft.cc/) · [Download](https://www.camcraft.cc/download/) · [Video tutorials](https://www.youtube.com/@CamCraftTutorials/)

### 🔌 On the electronics bench: kicad-agent

**[kicad-agent](https://github.com/NeoTech/kicad-agent)** lets a coding agent design circuit boards in KiCad 10: JSON in, JSON out. It finds real parts, draws the schematic, places and routes two-layer boards, and writes the order files.

KiCad checks each step, and order files only come out when the checks have no errors. It runs on Linux, or inside the KiCad container. It is new, so have a person look at a board before you order it.

```sh
kicad-agent part_search '{"query":"100nF 0402 X7R"}'
kicad-agent check '{"project":"/work/led"}'
```

### 🤖 Running a crew of coding agents

CamCraft is built with many coding agents working side by side. These are the tools that keep them from tripping over each other. Each one works on its own, and homebase sets up coor, roost and buildq in one go.

| Project | What it does |
| :-- | :-- |
| **[homebase](https://github.com/NeoTech/homebase)** | Makes one Linux server ready for several agents: tools, folders and logins |
| **[agent-swarm](https://github.com/NeoTech/agent-swarm)** | `coor`: a shared channel, issue leases, review locks and a merge queue, on your own Cloudflare account |
| **[roost](https://github.com/NeoTech/roost)** | Brings agent sessions back after a crash or a reboot: same tmux pane, same conversation |
| **[buildq](https://github.com/NeoTech/buildq)** | Lets all builds share one pool of threads, and slows them down when memory, disk or heat gets tight |
| **[vllm-tui](https://github.com/NeoTech/vllm-tui)** | Live terminal dashboard for vLLM servers: throughput, latency, KV cache and speculative decoding |
| **[rusty-council](https://github.com/NeoTech/rusty-council)** | Terminal group chat where several AI agents argue with you, then build the result together |

```sh
buildq cargo test                # wait for a turn, then share the threads
buildq top                       # watch all builds live
roost init                       # write the settings from what runs now
roost install                    # look after the sessions, once a minute
vllm-tui -u gpu-box:18300        # is the model server keeping up?
```

### 🖥️ Around the desk

| Project | What it does |
| :-- | :-- |
| **[Ghostpane](https://github.com/NeoTech/ghostpane)** | tmux-style panes for Windows 11 desktop windows, with a layout for each virtual desktop |
| **[GH Local Proxy](https://github.com/NeoTech/gh-local-proxy)** | Work on GitHub projects locally, issues and pull requests too, and push everything later |
| **[rs-rok](https://github.com/NeoTech/rsrok)** | ngrok-style tunnels through your own Cloudflare Worker, or self-hosted in Docker |
| **[issues-board](https://github.com/NeoTech/github-project-tui)** | This tool allows for tracking your issues, prs and roadmaps from a TUI, alot of other features as well. |

```sh
glp work-locally on              # gh repo create now stays on this computer
glp repo push-all my-idea        # play it all back to GitHub
rsrok http 8080 --name myapp     # local port, public HTTPS
rsrok tcp 5432 --name mydb       # raw TCP works too
```

Smaller terminal tools: [github-project-tui](https://github.com/NeoTech/github-project-tui) for issues and Actions, [traefik-configurator](https://github.com/NeoTech/traefik-configurator) for Traefik config files, and [rscmon](https://github.com/NeoTech/rscmon) for watching Windows resources.

## Also on the bench

**Fusion 360 generators:** [weldments](https://github.com/NeoTech/Fusion360-Weldments), [sprockets](https://github.com/NeoTech/Fusion360-SprocketGenerator), [cycloid rack and pinion](https://github.com/NeoTech/Fusion360-Cycloid-rack-and-pinion)

Found a bug or have an idea? Open an issue on the project it belongs to.
