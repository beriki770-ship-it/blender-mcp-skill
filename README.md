# blender-mcp

A Claude Code skill for driving Blender through the official [Blender MCP server](https://projects.blender.org/blender/blender-mcp) — the blender.org extension that exposes a running Blender instance (and headless `.blend` file work) to Claude.

The MCP server gives Claude the tools. This skill teaches it how to use them without wrecking your scene.

## What it fixes

Without guidance, a model working in Blender tends to:

- guess object names instead of inspecting the scene first
- run operators in the wrong mode, which fails silently
- forget that *active* and *selected* are different things
- claim a change worked without ever looking at the viewport
- write one giant bpy script that dies halfway and leaves the scene half-mutated
- recall bpy signatures from training data that no longer match your Blender version

The skill turns each of these into a rule with the reasoning attached.

## What's inside

One `SKILL.md`, seven sections:

1. **Two modes** — live GUI session (socket :9876) vs. headless `_for_cli` on a file path, and how to detect which one you're in instead of assuming
2. **Inspect before touching** — scene/file summaries before any edit
3. **bpy execution rules** — mode, selection, depsgraph, bmesh, chunked scripts
4. **Visual verification** — screenshot or viewport-render after every meaningful change; before-shots as rollback references
5. **Version-correct docs** — query the bundled API/manual docs instead of recalling from memory
6. **File safety** — backup copies before big edits, confirmation before destructive ops
7. **Hand-offs** — where scene work ends and web export begins

## Install

Copy the folder into your skills directory:

```
~/.claude/skills/blender-mcp/SKILL.md
```

Or open `blender-mcp.skill` in the Claude desktop app and click **Save skill**.

Prerequisite: the official Blender MCP extension connected in Claude, and for live mode, Blender running with its MCP add-on server enabled.

## License

MIT for the skill text. Blender and the Blender MCP server are their own projects with their own licenses.
