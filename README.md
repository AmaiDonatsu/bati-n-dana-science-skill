# Science Skills Extension

A Gemini CLI extension that provides deep knowledge and practical tools for scientific education and research.

## Installation

### From Local Path

```bash
gemini extensions install c:\Users\rodol\development\skills\science-skills
```

### For Development (Linked)

```bash
gemini extensions link c:\Users\rodol\development\skills\science-skills
```

## Available Skills

### Chemistry

Deep understanding of chemistry through a technical-philosophical approach, for research and education tasks.

**Features:**
- 🔬 **Theoretical Knowledge**: Atomic structure, chemical reactions, electron configuration
- 📜 **Historical Context**: Chain of thought from Democritus to Einstein  
- 🧮 **Practical Formulas**: Python scripts for physics/chemistry calculations
- ⚛️ **Elements Database**: Detailed information about chemical elements

## Custom Commands

| Command | Description |
|---------|-------------|
| `/chemistry:formulas` | Execute chemistry formula calculations |
| `/chemistry:learn` | Learn about chemistry topics |
| `/chemistry:element` | Get detailed information about a chemical element |

## Usage Examples

### Execute a Formula

```
/chemistry:formulas
> Calculate brownian motion with t=10, T=298, eta=0.001, r=0.000001
```

### Learn About Chemistry

```
/chemistry:learn
> Explain the historical development of atomic theory
```

### Get Element Information

```
/chemistry:element
> Tell me about hydrogen
```

## Directory Structure

```
science-skills/
├── gemini-extension.json    # Extension manifest
├── GEMINI.md                # Agent context and instructions
├── commands/
│   └── chemistry/           # Custom slash commands
│       ├── formulas.toml
│       ├── learn.toml
│       └── element.toml
└── skills/
    └── chemistry/           # Chemistry skill content
        ├── SKILL.md         # Skill overview
        ├── scripts/
        │   └── formulas.py  # Calculation scripts
        ├── subtopics/
        │   ├── atom-level-1.md
        │   └── elements/
        └── docs/
```

## License

MIT License - See [LICENSE](LICENSE) for details.
