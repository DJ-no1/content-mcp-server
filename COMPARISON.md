# Remotion vs Manim MCP Server Comparison

This document compares the **TypeScript-based Remotion MCP server** with the **Python-based Manim MCP server** you provided.

## Architecture Comparison

### Python + Manim MCP Server

```python
from mcp.server.fastmcp import FastMCP
import subprocess

mcp = FastMCP()

@mcp.tool()
def execute_manim_code(manim_code: str) -> str:
    """Execute the Manim code"""
    # Write code to temp file
    # Run manim executable as subprocess
    # Return success/failure message
```

**Key characteristics:**

- Language: Python
- Framework: FastMCP (simpler API)
- Rendering: Shell out to `manim` executable
- Input: Raw Python code as string
- Process: Write → Execute → Capture output

### TypeScript + Remotion MCP Server

```typescript
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { renderMedia, getCompositions } from "@remotion/renderer";
import { bundle } from "@remotion/bundler";

const mcpServer = new McpServer({
  name: "remotion-mcp-server",
  version: "0.1.0",
});

mcpServer.registerTool(
  "remotion_render_composition",
  {
    description: "Render a single Remotion composition to an MP4 file.",
    inputSchema: {
      /* zod schema */
    },
  },
  async (args) => {
    // Bundle the Remotion project
    // Get compositions and validate
    // Render directly via API
    // Return structured output
  }
);
```

**Key characteristics:**

- Language: TypeScript
- Framework: MCP SDK (full-featured API)
- Rendering: Direct API calls to `@remotion/renderer`
- Input: Structured params (projectPath, compositionId, props)
- Process: Bundle → Validate → Render → Return paths

## Feature Comparison

| Feature                | Manim (Python)           | Remotion (TypeScript)                   |
| ---------------------- | ------------------------ | --------------------------------------- |
| **Code execution**     | String-based Python code | Structured composition references       |
| **Type safety**        | Runtime validation       | Compile-time + Zod schemas              |
| **Composition reuse**  | Write new code each time | Reference existing compositions         |
| **Props/parameters**   | Embedded in code         | Typed props object                      |
| **Multiple segments**  | Not implemented          | ✅ Sequence + merge via ffmpeg          |
| **Cleanup**            | Basic temp dir removal   | ✅ Safe scoped cleanup                  |
| **Output control**     | Fixed by script          | Configurable (fps, codec, duration)     |
| **Browser automation** | N/A                      | Chrome Headless Shell (auto-downloaded) |

## Workflow Comparison

### Manim Workflow

1. User provides full Python/Manim code as string
2. Server writes code to `scene.py`
3. Server runs `manim -p scene.py` as subprocess
4. Video generated in temp directory
5. User manually cleans up with separate tool call

**Example usage:**

```python
execute_manim_code("""
from manim import *
class MyScene(Scene):
    def construct(self):
        text = Text("Hello World")
        self.play(Write(text))
""")
```

### Remotion Workflow

1. User references existing composition by ID
2. User passes typed props for customization
3. Server bundles and validates composition
4. Server renders via API (no subprocess)
5. Returns structured output with paths

**Example usage:**

```json
{
  "compositionId": "HelloWorld",
  "props": { "titleText": "Custom Title" },
  "fps": 30,
  "durationInFrames": 120
}
```

## Advanced Features

### Sequence Rendering & Merging (Remotion only)

The Remotion server can render multiple segments and merge them into one video:

```typescript
renderSequenceAndMerge({
  segments: [
    { compositionId: "Intro", props: {}, durationInFrames: 60 },
    { compositionId: "Main", props: { data: [...] }, durationInFrames: 180 },
    { compositionId: "Outro", props: {}, durationInFrames: 60 }
  ],
  outName: "final-video.mp4"
})
```

This is powered by:

- Individual segment renders
- `fluent-ffmpeg` + `ffmpeg-static` for concat demuxing
- Automatic temp file management

## Technology Stack

### Manim Stack

- **Runtime:** Python 3.x
- **Library:** Manim Community Edition
- **MCP:** FastMCP (simplified wrapper)
- **Dependencies:** Subprocess, tempfile, shutil
- **Output:** MP4 via Manim's internal pipeline

### Remotion Stack

- **Runtime:** Node.js 18+ (TypeScript)
- **Library:** Remotion 4.x (React-based)
- **MCP:** `@modelcontextprotocol/sdk` (full SDK)
- **Bundler:** `@remotion/bundler` (Webpack-based)
- **Renderer:** `@remotion/renderer` (Puppeteer-based)
- **Video processing:** `fluent-ffmpeg` + `ffmpeg-static`
- **Output:** MP4, H264/H265/VP8/VP9/ProRes codecs

## Use Case Fit

### When to use Manim MCP Server

- ✅ Mathematical animations and diagrams
- ✅ Educational content with LaTeX equations
- ✅ Programmatic geometry/graph animations
- ✅ Python-first workflow
- ✅ Quick scripting without project setup

### When to use Remotion MCP Server

- ✅ Data visualization videos
- ✅ Programmatic video editing
- ✅ React component reuse
- ✅ Multi-segment production workflows
- ✅ Type-safe props and composition systems
- ✅ Web-based rendering (SSR-friendly)
- ✅ Integration with existing TypeScript/React projects

## Example: Same Output, Different Approaches

### Task: Render "Hello World" video

**Manim approach:**

```python
execute_manim_code("""
from manim import *

class HelloWorld(Scene):
    def construct(self):
        text = Text("Hello World", font_size=100)
        text.set_color(WHITE)
        self.play(FadeIn(text))
        self.wait(2)
""")
```

**Remotion approach:**

```typescript
// HelloWorld.tsx (reusable component)
export const HelloWorld: React.FC<{ titleText: string }> = ({ titleText }) => {
  const frame = useCurrentFrame();
  const opacity = interpolate(frame, [0, 30], [0, 1]);

  return (
    <AbsoluteFill style={{ backgroundColor: "#0b1021" }}>
      <h1 style={{ color: "white", fontSize: 100, opacity }}>{titleText}</h1>
    </AbsoluteFill>
  );
};

// Tool call
renderComposition({
  compositionId: "HelloWorld",
  props: { titleText: "Hello World" },
});
```

## Summary

Both approaches are valid but serve different paradigms:

- **Manim** = Code-as-input, Python-native, math/education focused
- **Remotion** = Component-as-input, TypeScript-native, web/data-viz focused

The **Remotion MCP server** offers:

- Stronger type safety
- Better composition reuse
- Advanced merging capabilities
- Integration with React ecosystem

The **Manim MCP server** offers:

- Simpler mental model (just write code)
- Familiar to Python developers
- Specialized for mathematical content
- No build/bundle step needed

Choose based on your content type and team expertise! 🎬
