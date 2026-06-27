# Taste (Continuously Learned by [CommandCode][cmd])

[cmd]: https://commandcode.ai/

# content-structure
- Structure learning content as lesson + exercise pairs (learn basics, then exercise to check understanding), with "challenges" as a separate category for problem-solving, decision-making, architecture, planning, and bug fixing. Confidence: 0.70
- Use complex assertions (not just simple in/out pairs) and AST rules to validate user code structure for test cases. Confidence: 0.70

# tech-stack
See [tech-stack/taste.md](tech-stack/taste.md)
# architecture
- Sandbox user code execution inside an iframe with `sandbox="allow-scripts"` (no same-origin, no popups, no forms), communicating results via `postMessage`. Confidence: 0.65

# responsive
- Support tablets and smaller laptops with a stacked responsive layout, but block mobile phone access entirely. Confidence: 0.70

