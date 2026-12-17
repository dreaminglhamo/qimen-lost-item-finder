# Qimen Lost Item Finder (`qimen-xunwu`)

An AI Agent Skill powered by traditional Chinese **Qimen Dunjia (奇门遁甲)** spatio-temporal reasoning and structured knowledge retrieval to help users analyze and locate lost items.

## Architecture & Repository Structure

This skill follows the standard Agent Skills specification, pairing a core workflow prompt (`SKILL.md`) with modular domain reference documents (`references/`) for progressive context loading:

```text
qimen-xunwu/
├── SKILL.md                        # Core agent instructions, workflow & prompt triggers
├── README.md                       # Documentation & installation guide
└── references/                     # Modular Qimen Dunjia reasoning knowledge base
    ├── quyongshen.md               # Subject Symbol Selection (取用神) rules by item category
    ├── duanzaina.md                # Spatial & Environmental Location Analysis (断在哪)
    ├── yingqi.md                   # Recovery Timing & Probability Estimation (断应期)
    ├── anli-zhuzi.md               # Case Study: Locating lost beads/jewelry (珠子案例)
    ├── anli-yifu.md                # Case Study: Locating lost clothing/apparel (衣服案例)
    ├── anli-dianxian.md            # Case Study: Locating lost cables/electronics (电线案例)
    └── anli-jiezhi.md              # Case Study: Locating lost rings/small valuables (戒指案例)
```

## Key Capabilities

* **Dynamic Symbol Mapping (`quyongshen`)**: Automatically selects the appropriate primary symbol (用神) based on the lost object's material, function, and category.
* **Spatial & Environmental Deduction (`duanzaina`)**: Evaluates the Nine Palaces (九宫), Eight Doors (八门), and Nine Stars (九星) to infer indoor/outdoor orientation, height, surrounding objects, and whether the item is hidden or moved.
* **Timing & Outcome Forecasting (`yingqi`)**: Calculates estimated recovery timeframes and likelihood based on stem-branch interactions.
* **Few-Shot Case Grounding (`anli-*`)**: Includes real-world reference cases across different object types (rings, cables, clothing, beads) to ensure grounded, consistent reasoning rather than generic hallucinations.

## Installation

### Option 1: Clone into your Agent Skills directory
```bash
git clone https://github.com<your-username>/qimen-lost-item-finder.git ~/.codex/skills/qimen-xunwu
```

### Option 2: Direct Skill Package
If you use a skill manager that supports `.skill` archives, you can also import the packaged release directly.

## Usage Example

Once installed, simply describe the lost item and the time you noticed it missing in your AI agent (e.g., Codex CLI, Claude Code):

> *"I lost my silver ring this afternoon around 2:30 PM. Can you use `qimen-xunwu` to analyze where it might be and when I might find it?"*

## License
MIT License
