# Content MCP Servers

This repository contains MCP (Model Context Protocol) servers for programmatic video generation using different frameworks.

## Available Servers

### 🎨 Remotion MCP Server (TypeScript)

**Location:** `remotion-mcp-server/`

A TypeScript-based MCP server that renders videos using Remotion (React-based video framework).

**Features:**

- ✅ Render single compositions to MP4
- ✅ Render and merge multiple video segments
- ✅ Type-safe props and composition system
- ✅ Support for H264, H265, VP8, VP9, ProRes codecs
- ✅ Powered by `@remotion/renderer` and `ffmpeg`

**Quick start:**

```bash
cd remotion-mcp-server
npm install
npm run build
npm run test:render  # Test rendering
npm start            # Run MCP server over stdio
```

See [`remotion-mcp-server/README.md`](./remotion-mcp-server/README.md) for details.

### 📐 Manim MCP Server (Python)

**Status:** Reference implementation (see comparison doc)

A Python-based MCP server that executes Manim code for mathematical animations.

**Features:**

- Execute Python/Manim code dynamically
- Generate educational math animations
- LaTeX equation support

## Comparison

See [COMPARISON.md](./COMPARISON.md) for a detailed comparison of Manim vs Remotion approaches, including:

- Architecture differences
- Workflow comparison
- Technology stacks
- Use case recommendations

## Example Projects

### `example-videos/hello-world`

A sample Remotion project that the MCP server can render. Contains a basic HelloWorld composition.

## How It Works

Both servers implement the Model Context Protocol, allowing AI assistants to:

1. Call video rendering tools via structured JSON-RPC
2. Pass composition parameters and props
3. Receive video file paths for playback/sharing

**Remotion workflow:**

```
User request → MCP tool call → Bundle composition → Render with props → Return MP4 path
```

## License

MIT
