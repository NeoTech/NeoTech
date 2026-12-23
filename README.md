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

| Project | What it is |
| :-- | :-- |
| ⚙️ **[CamCraft](https://github.com/NeoTech/Camcraft)** | CAM for CNC mills and lathes: 3D model in, G-code out |
| 👻 **[Ghostpane](https://github.com/NeoTech/ghostpane)** | tmux-style panes for Windows 11 desktop windows |
| 🚦 **[GH Local Proxy](https://github.com/NeoTech/gh-local-proxy)** | Work on GitHub projects locally, push everything later |
| 🚇 **[rs-rok](https://github.com/NeoTech/rsrok)** | ngrok-style tunnels through your own Cloudflare Worker |
| 🐝 **[agent-swarm](https://github.com/NeoTech/agent-swarm)** | Coordination broker for coding agents sharing a project |
| 📈 **[vllm-tui](https://github.com/NeoTech/vllm-tui)** | Live terminal dashboard for vLLM servers |
| 🏛️ **[rusty-council](https://github.com/NeoTech/rusty-council)** | Terminal group chat between you and several AI agents |

### ⚙️ CamCraft

[![Stars](https://img.shields.io/github/stars/NeoTech/Camcraft?style=flat)](https://github.com/NeoTech/Camcraft)
[![Release](https://img.shields.io/github/v/release/NeoTech/Camcraft)](https://github.com/NeoTech/Camcraft/releases/latest)

<a href="https://www.camcraft.cc/"><img src="https://raw.githubusercontent.com/NeoTech/Camcraft/main/screenshot.png" alt="CamCraft with a part held in a vise in the 3D viewport" width="720"></a>

A clean-room CAM system on an ECS core with an egui interface. It covers 2D and 3D milling, drilling, multi-axis work and turning, with post processors for Fanuc, Haas, Heidenhain, LinuxCNC and more.

Every toolpath is checked against the part, stock and fixtures before it can be posted. It is pre-1.0, so dry-run before you cut metal.

[Website](https://www.camcraft.cc/) · [Download](https://www.camcraft.cc/download/) · [Video tutorials](https://www.youtube.com/@CamCraftTutorials/)

### 👻 Ghostpane

```text
Win+Shift+<        split side by side
Win+Shift+-        split top and bottom
Win+Shift+arrows   move the window to the next pane
```

Split the screen, lock programs into panes and move them around from the keyboard. Each virtual desktop has its own layout, and `ghostctl` scripts all of it. Quit, and every window stays where it is.

### 🚦 GH Local Proxy

[![Release](https://img.shields.io/github/v/release/NeoTech/gh-local-proxy)](https://github.com/NeoTech/gh-local-proxy/releases/latest)

```sh
glp work-locally on              # gh repo create now stays on this computer
glp repo push-all my-idea        # play it all back to GitHub
```

Sits between `gh`, `git push` and GitHub. It shows what your coding agents send, stays under the rate limits, and keeps pushes on your computer until you send them. Local repositories get issues, pull requests and workflows too. There is an egui app for Windows and a CLI for Windows and Linux.

### 🚇 rs-rok

```sh
rsrok http 8080 --name myapp     # local port, public HTTPS
rsrok tcp 5432 --name mydb       # raw TCP works too
```

The Worker is embedded in the binary and deploys to your own Cloudflare account. You can also self-host it in Docker, with no account at all.

### 🐝 agent-swarm

`coor` lets several coding agents work on one project without colliding, and without a human carrying messages between them. It provides a shared channel, leases on issues, a review lock and a work dispatcher. The CLI is Rust and the broker is TypeScript on Cloudflare Workers.

### 📈 vllm-tui

```sh
vllm-tui -u gpu-box:18300        # live dashboard
vllm-tui rates 30s --json        # the same numbers, for scripts
```

Shows throughput, prefill, latency, KV cache use and speculative decoding acceptance. It is a single binary, and everything the dashboard does also works from the CLI.

### 🏛️ rusty-council

```text
/discuss egui or HTML for the shop?        # views, then reactions
/solve How should we store chat history?   # argue until nobody objects
```

Each member has its own model, session and permissions. Let them argue, then have them build the result together in a folder you choose.

## Also on the bench

- **More terminal tools:** [github-project-tui](https://github.com/NeoTech/github-project-tui), [traefik-configurator](https://github.com/NeoTech/traefik-configurator), [rscmon](https://github.com/NeoTech/rscmon)
- **Fusion 360 generators:** [weldments](https://github.com/NeoTech/Fusion360-Weldments), [sprockets](https://github.com/NeoTech/Fusion360-SprocketGenerator), [cycloid rack and pinion](https://github.com/NeoTech/Fusion360-Cycloid-rack-and-pinion)

Found a bug or have an idea? Open an issue on the project it belongs to.
