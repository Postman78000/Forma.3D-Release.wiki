# AI agent: model in plain language

Forma.3D can be driven by an AI assistant that supports **MCP** (*Model Context Protocol*), such as Claude Code, Claude Desktop, GitHub Copilot (VS Code) or Cursor. You describe the part and the agent builds it **in the real application**, in front of you, with the same commands you would use.

> **Good to know** · The program itself contains no AI and calls no service: the assistant, installed separately, controls Forma.3D. Every action creates an **ordinary history step** that you can edit, reorder or undo by hand.

## What the agent can do

| Area | Examples |
| --- | --- |
| Project and files | new project, open, save, import (STEP, STL, OBJ, 3MF, SVG, image), export (STL, OBJ, STEP) |
| Parameters | create names (`Width`, `Thickness`…) and link dimensions with `=Width` |
| Sketches | drawings on a plane or a face, constraints and dimensions, projection, offset, text |
| Solids | box, cylinder, sphere, torus, pipe, coil, extrude, revolve, sweep, loft, thicken, rib, emboss, drill, pattern, mirror |
| Edit | fillet, chamfer, hollow, combine, cut, move, scale, face edits |
| Mesh | repair, simplify, convert to solid |
| History | undo, redo, edit a step or a parameter afterwards |
| Checking | 3D view captures, sections, face and edge lists, project state and errors |

Safeguards: a step whose computation fails is cancelled; nothing runs while a sketch or a command is open; an existing file is only replaced on request.

## Installing the agent

1. Run the Forma Studio installer (.exe). After the language choice, it offers to **install the AI agent**.
2. Pick the working folder (default `Documents\Forma Studio Agent`, about 100 MB) and **tick the AI clients to set up** (several choices possible): Claude Code / Claude Desktop, GitHub Copilot, Cursor, OpenAI Codex, Gemini CLI, Mistral Vibe, Grok Build. The installer copies the MCP server, a portable Node.js, the manual and a `Projets` folder, then, for the ticked clients only, the “forma3d-modeler” agent and the server declaration. Your choice is kept on an update; unticking a client when you run the installer again removes its files.
3. For **Claude Code**: open a terminal in that folder and run `claude`. Forma Studio starts by itself with its server; if it is closed, the server relaunches it.
4. For **Claude Desktop** or another MCP client: merge the supplied `claude_desktop_config.json` (stdio server: the folder's `node.exe`, argument `forma-mcp.mjs`, variables `FORMA_EXE` and `FORMA_WORKDIR`).
5. For **GitHub Copilot** (VS Code): see below.
6. For **Cursor**: see further down.
7. For **OpenAI Codex**, **Gemini CLI**, **Mistral Vibe** or **Grok Build**: see further down.

### Using GitHub Copilot in VS Code

The installer also prepares the Copilot version of the agent in the same folder: `.vscode/mcp.json` (the `forma3d` server), `.github/agents/forma3d-modeler.agent.md` (custom agent), `.github/skills/` (skills) and `.github/copilot-instructions.md`.

1. Open the agent folder in VS Code (recent version, GitHub Copilot Chat extension).
2. In the Chat view, switch to **Agent mode**, then start the server: command “MCP: List Servers” › `forma3d` › Start, and trust it when asked.
3. Pick the **forma3d-modeler** agent in the agent picker and describe your part: the prompts below work as they are.

> **Good to know** · The Copilot version is generated from the Claude agent and has not been proven on complex parts: the `forma_*` tools are the same, but behavior depends on the model chosen in Copilot. If the tools do not show up, check that the `forma3d` server is started and ticked in the Chat tools list.

> **Security** · Enabling the agent opens a local debugging port (127.0.0.1:9333) that programs on this computer can use. To turn it off, delete the `agent.txt` file in Forma Studio's installation folder. Uninstalling removes the agent and keeps `Projets`.

### Using Cursor

The installer prepares `.cursor/mcp.json` (the `forma3d` server) and the `.cursor/agents/forma3d-modeler.md` subagent in the agent folder. Cursor also reads `AGENTS.md` and the skills in `.agents/skills`.

1. Open the agent folder in Cursor.
2. In Cursor's settings, **MCP** section, enable the `forma3d` server.
3. In the chat in Agent mode, ask for your part or invoke the `forma3d-modeler` subagent.

**Example prompt for Cursor** (symmetric part: the agent models one half, mirrors it and joins the two bodies):

> Use the forma3d-modeler subagent. Create a new Forma.3D project and model a symmetric U-shaped bracket: 80 mm overall width (a `Width` parameter), 40 mm high, 30 mm deep, 4 mm thick. Drill two 5 mm holes in each wing, 10 mm from the top edge. Fillet the bottom corners with a 3 mm radius. Take an isometric capture and give me the bounding box.

The agent should build one wing, copy it with `forma_mirror`, join the bodies with `forma_combine`, then fillet last. This example is not illustrated: it has not been tried in Cursor.

> **Good to know** · This setup follows guides and Cursor's documentation but has not been tried with it: the exact subagent format was not verified in the official documentation.

### Using Codex (GPT), Gemini CLI, Mistral Vibe or Grok Build

GPT, Gemini, Mistral and Grok are models: what matters is the **client** running them. These four command-line clients read an instructions file (`AGENTS.md`, or `GEMINI.md` for Gemini), so none of them needs a dedicated agent: the installer puts the full “forma3d-modeler” instructions there, with the skills in `.agents/skills/` and each client's own server declaration.

| Client | Configuration written | Instructions |
| --- | --- | --- |
| OpenAI Codex | `.codex/config.toml` | `AGENTS.md`, skills in `.agents/skills` |
| Gemini CLI | `.gemini/settings.json` | `GEMINI.md` |
| Mistral Vibe | `.vibe/config.toml` | `AGENTS.md`, skills in `.agents/skills` |
| Grok Build | `.grok/config.toml` | `AGENTS.md` |

Start the client in the agent folder and accept it as a **trusted folder** if asked (Codex and Vibe ignore the configuration of an untrusted folder). Then check that the `forma3d` server is connected (`/mcp` in Codex, Gemini and Vibe).

> **Good to know** · These configurations follow each client's documentation but have not been tried with each one. Gemini CLI and Grok Build may not load skills by themselves: the instructions then ask to read `.agents/skills/forma3d-mcp/SKILL.md` before modeling. GPT, Gemini and Grok models are also available in GitHub Copilot: the Copilot agent above uses them unchanged.

## Writing a good prompt

- **Give dimensions in mm** and what the part is for (mounting, snap fit, FDM printing…).
- **Ask for parameters** for dimensions that may change: “with named parameters”.
- **Name the bodies**, so later instructions can refer to them (“drill the bracket…”).
- **Work in steps**: a simple part first, then edits (“fillet…”, “add…”).
- **Ask for a check**: “verify with a capture and a section”, “give me the bounding box”.
- Face and edge numbers **change when the geometry changes**: the agent re-reads them before each edit; you can also describe them (“the top face”, “the inner corner edge”).

## Example prompts

### 1. A mounting bracket with holes and a fillet

> Create a new project. Model an L-shaped mounting bracket: 60 mm base, 50 mm height, 5 mm thickness, 40 mm width, with a `Width` parameter and a `Thickness` parameter. Drill two 5 mm counterbored holes (9 mm counterbore, 2 mm deep) in the base, 10 mm from the edges, and two 5 mm holes in the vertical leg. Fillet the inner corner with a 4 mm radius. Finish with an isometric capture.

![Mounting bracket built by the agent](images/agent/equerre.jpg)

*Result: six ordinary history steps (parameters, L-profile sketch, extrusion linked to the width parameter, two drillings, fillet). The screenshots come from a French session, where the parameters are named `Largeur` (Width) and `Epaisseur` (Thickness).*

### 2. Changing a dimension afterwards

> Set `Width` to 70 mm and show me the result.

![Same bracket after changing the Width parameter](images/agent/equerre-parametre.jpg)

*The extrusion, linked to the parameter with `=Width`, is recomputed; a “Project parameters” step is added to the history. The holes keep the coordinates given at the start: to make them follow too, ask for them “linked to the parameter”.*

### 3. A vase by revolving a profile

> On the XY plane, draw the half-profile of a 120 mm tall vase: 4 mm bottom, 84 mm diameter belly at about 55 mm height, flared neck with a 22 mm inner radius, wall of about 4 mm. Revolve it around the Y axis and name the body “Vase”.

![Vase obtained by revolving a profile](images/agent/vase.jpg)

*The closed profile (wall included) is a single region: a full revolution directly gives a hollow body, with no shelling.*

### 4. Other common requests

These prompts use the same tools; they are not illustrated here.

| Need | Prompt |
| --- | --- |
| Box with lid | “Create an 80 × 50 × 30 mm box, hollowed to 2 mm, open at the top, then a lid that fits with 0.3 mm clearance.” |
| Repeated holes | “Drill a 4 mm hole at the corner of the plate and repeat it as a 3 × 2 grid with a 20 mm pitch.” |
| Embossed text | “Write “FORMA” 1 mm raised on the top face of the plate (emboss).” |
| Threaded part | “Drill an M6 tapped hole 12 mm deep in the top face, modeled thread.” |
| Inspection | “Cut the part with the YZ plane and tell me the thinnest wall you can see.” |
| Repair | “Import `part.stl`, repair the mesh, simplify it to 50,000 triangles and convert it to a solid if possible.” |
| Printing | “Export as STL at fine precision and as STEP into the Projets folder.” |
| Fixing | “The last step is in error: explain why and suggest a fix.” |

## When the result is not what you expected

- Ask the agent to **undo the last step**, or undo yourself with `Ctrl`+`Z`: it is the same stack.
- A hole or fillet in the wrong place often comes from a **wrongly designated face or edge**: be specific (“top face”, “edge at point X, Y, Z”).
- Double-click a history step to **edit it by hand**: the agent has no special rights.
- An MCP server that is already running keeps its old tool schema until Claude Code is restarted.

See also: [User Manual](User-Manual-en-US).
