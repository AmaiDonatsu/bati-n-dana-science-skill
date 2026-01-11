# Science Skills Extension

This extension provides deep knowledge and practical tools for scientific education and research.

## Available Skills

| Skill | Description | Path |
|-------|-------------|------|
| **Chemistry** | Deep understanding of chemistry through a technical-philosophical approach | `skills/chemistry/SKILL.md` |

---

## How to Use This Extension

### Accessing Skill Content

Each skill is organized in its own directory under `skills/`. To explore a skill:

1. Read the skill's main file (`SKILL.md`) for an overview and index
2. Navigate to subtopics for detailed content
3. Use scripts for calculations when available

### Chemistry Skill

The Chemistry skill provides:

- **Theoretical knowledge**: Atomic structure, chemical reactions, electron configuration
- **Historical context**: Chain of thought from Democritus to Einstein
- **Practical formulas**: Python scripts for physics/chemistry calculations

#### Executing Chemistry Formulas

To run a chemistry formula, use the `run_command` tool:

```bash
python ${extensionPath}/skills/chemistry/scripts/formulas.py [formula_name] [args...]
```

**Available Formulas:**

| Formula | Description | Arguments |
|---------|-------------|-----------|
| `brownian_motion` | Einstein's Brownian Motion (D × t) | `t` (s), `T` (K), `eta` (Pa·s), `r` (m) |

**Example:**
```bash
python ${extensionPath}/skills/chemistry/scripts/formulas.py brownian_motion 10 298 0.001 0.000001
```

---

## Resources Index

### Chemistry Resources

- [Chemistry Skill Overview](skills/chemistry/SKILL.md)
- [Atom Level 1 - Foundations](skills/chemistry/subtopics/atom-level-1.md)
- [Elements Database](skills/chemistry/subtopics/elements/)
  - [Hydrogen](skills/chemistry/subtopics/elements/hydrogen/)
  - [Helium](skills/chemistry/subtopics/elements/helium/)

---

## Agent Instructions

When a user asks about chemistry or science topics:

1. **Search relevant subtopics** in the `skills/` directory
2. **Use the formulas script** when calculations are needed
3. **Provide educational content** with historical and philosophical context
4. **Reference specific documents** when explaining concepts
