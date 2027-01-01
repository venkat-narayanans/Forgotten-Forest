<a href=".github/readme/model.stl">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset=".github/readme/hero-still.webp">
    <img src=".github/readme/hero.webp" width="100%" alt="A low-poly forest camp passes from day to night: the fire and lanterns glow, and eyes blink between the trees">
  </picture>
</a>

<p align="center"><sub>Click the scene to open it as a 3D model you can turn and zoom.</sub></p>

# The Forgotten Forest

> The forest remembers everything. The explorers remember nothing.

An atmospheric multiplayer survival-adventure game for **8–12 players per Roblox server**, written in Luau. Explorers establish a Safe Haven at the edge of a mysterious forest, gather resources, craft tools, investigate abandoned places, uncover ancient secrets, and survive increasingly dangerous nights.

## One day takes 20 minutes

```mermaid
flowchart LR
    A["Morning<br>3 min"] --> B["Afternoon<br>5 min"] --> C["Sunset<br>2 min"] --> D["Night<br>7 min"] --> E["Dawn<br>3 min"] --> A
```

Explore and gather while it's light, get back before sunset, then defend, hide or investigate until dawn.

## The way in

**Safe Haven** → **Whispering Woods** → **Abandoned Village** → **Crystal Caverns** → **Ancient Grounds**, where the Forest Guardian waits.

## Open it up

<details>
<summary><b>Project structure</b></summary>
<br>

```text
TheForgottenForest/
├── docs/                         # Specification and development logs
├── src/                          # Luau source code mapped to DataModel
│   ├── ReplicatedStorage/
│   ├── ServerScriptService/
│   ├── ServerStorage/
│   ├── StarterPlayer/
│   ├── StarterGui/
│   └── Workspace/
├── tests/                        # Automated unit and integration tests
├── tools/                        # Scaffolding and build tools
├── README.md
└── CHANGELOG.md
```

</details>

<details>
<summary><b>Documentation</b></summary>
<br>

- [Start here](docs/README_FIRST.md)
- [Game design](docs/01_GAME_DESIGN_DOCUMENT.md)
- [Technical architecture](docs/02_TECHNICAL_ARCHITECTURE.md)
- [World and level design](docs/03_WORLD_AND_LEVEL_DESIGN.md)
- [Test report](docs/TEST_REPORT.md)
- [Agent instructions](docs/00_MASTER_AGENT_INSTRUCTIONS.md)
- [Changelog](CHANGELOG.md)

</details>
