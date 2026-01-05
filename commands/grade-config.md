---
name: grade-config
description: Grade CLAUDE.md and AGENTS.md files against best practices
parameters:
  - name: file
    description: Specific file to grade (CLAUDE.md or AGENTS.md)
    required: false
  - name: fix
    description: Auto-fix issues without prompting
    required: false
    default: false
skills:
  - grading-claude-agents-md
---

# Grade Config

Evaluates your CLAUDE.md (Claude Code) and AGENTS.md (Codex/OpenCode) configuration files against a comprehensive rubric.

## Usage

```
/grade-config                    # Grade all config files found
/grade-config --file CLAUDE.md   # Grade specific file
/grade-config --fix              # Auto-fix issues on approval
```

## What It Does

1. **Detects** CLAUDE.md and/or AGENTS.md files in your project
2. **Measures** file size (lines, bytes, estimated tokens)
3. **Scores** against a 100-point rubric:
   - Structure (25 pts)
   - Content Quality (25 pts)
   - PDA Implementation (25 pts)
   - Maintainability (25 pts)
4. **Generates** a detailed report with prioritized issues
5. **Offers** to implement improvements automatically

## Grading Scale

| Grade | Score | Meaning |
|-------|-------|---------|
| A | 90-100 | Excellent, minimal changes needed |
| B | 80-89 | Good, minor improvements recommended |
| C | 70-79 | Adequate, notable issues to fix |
| D | 60-69 | Poor, significant refactoring needed |
| F | <60 | Critical, major overhaul required |
