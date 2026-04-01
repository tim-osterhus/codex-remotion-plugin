---
description: Build or refactor a Remotion video project using shared schemas, calculateMetadata, and data-driven scene timing
argument-hint: [video brief]
allowed-tools: [Read, Glob, Grep, Bash, Write, Edit, WebFetch]
---

# Build Remotion Video

The user invoked this command with: $ARGUMENTS

## Instructions

When this command is invoked:

1. Read `skills/remotion-video-builder/SKILL.md`.
2. Use the official `remotion-documentation` MCP server or Remotion docs whenever API details are uncertain.
3. Model the input contract first:
   - shared props schema
   - timeline or event data
   - render profile
4. Register all renderable videos in `src/Root.tsx`.
5. Use `calculateMetadata` for dynamic duration, dimensions, transformed props, and output naming.
6. Use `<Series>` for scene order and `<Sequence>` for overlays or timed layers.
7. In Remotion v4.x projects, explicitly set `premountFor` on timed sequences that need assets ready before they appear.
8. Keep all `remotion` and `@remotion/*` packages on the exact same version.
9. If the task is about Millrace or the launch video system, also read `skills/remotion-video-builder/references/millrace-launch-video.md`.
10. Leave preview and render commands documented in package scripts or README.

## Example Usage

```
/remotion:build-video a 60 second launch video with 16:9 and 9:16 outputs
/remotion:build-video add a shared schema and calculateMetadata to this Remotion project
```
