# ADR-001: Meko is the single source of shared memory

Status: Accepted

## Decision
All shared project knowledge for DevSync lives in the Meko datapack named devsync-standards.
Claude Code and Cursor both read from and write to this datapack.

## Reason
Separate rules files such as CLAUDE.md and .cursorrules drift apart over time.
One shared datapack keeps every coding agent following the same rules.

## Consequences
- New decisions are saved to Meko, not copied into per-tool rules files.
- Agents search Meko before writing code.
- We do not build our own database to store project memory.