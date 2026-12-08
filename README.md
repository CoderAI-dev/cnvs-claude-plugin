# cnvs.app for Claude

![cnvs.app icon](./.claude-plugin/icon.png)

cnvs.app gives Claude a live whiteboard or kanban board that you and your team
see in the browser while Claude works on it. Ask Claude to sketch a
flowchart, lay out a brainstorm in sticky notes, turn meeting notes into a
sprint board, or tell you which tasks are overdue. Every change shows up for
everyone on the board within a moment, and anyone can keep editing by hand.
No signup is needed: share the board link and start.

This plugin bundles two things:

- **The cnvs.app connector.** It points Claude at the hosted MCP server
  `https://cnvs.app/mcp`. It needs no sign-in.
- **The `cnvs-boards` skill.** It teaches Claude to look at a board before
  placing anything, keep diagrams readable, pick the right task tool for
  kanban work, wait for collaborators' edits, and confirm with you before
  deleting what someone else made.

## Try it

After installing, ask Claude something like:

- "Create a cnvs.app whiteboard for our product brainstorm and add five
  sticky notes with ideas."
- "Draw a Mermaid flowchart of our signup flow on a new board."
- "Turn this list into a sprint board with priorities and owners."
- "What is overdue on https://cnvs.app/#<board-id>?"

## Tools

| Tool | What it does |
| --- | --- |
| `create_board` | Creates a whiteboard or kanban board, optionally pre-filled in one call |
| `open_board` | Opens a board by link or ID (creating it if missing) and subscribes to updates |
| `get_board`, `get_preview` | Read a board's exact content, or a compact SVG picture of its layout |
| `add_text`, `add_link`, `add_image`, `draw_stroke` | Add or replace text, sticky notes, Mermaid diagrams, links, images and strokes |
| `move`, `erase` | Reposition or delete one item |
| `wait_for_update` | Waits for the next edit by someone else on the board |
| `set_board_mode`, `rename_board` | Switch between whiteboard and kanban; name the board |
| `create_column`, `update_column`, `delete_column`, `set_lane`, `set_column_width` | Shape kanban columns and rows |
| `create_task`, `create_tasks`, `update_task`, `move_task`, `delete_task` | Manage task cards |
| `list_tasks`, `query_tasks`, `export_tasks` | List, filter, or export tasks as Markdown or CSV |

## What this plugin runs and sends

- The plugin contains no executable code, hooks or scripts. It ships a
  manifest, an MCP server entry, one skill file, an icon and a license.
- It connects to one service, `https://cnvs.app/mcp`, operated by Coder AI.
  Tool calls carry the board ID and the content you asked Claude to add or
  change. Results carry board content, item IDs, coordinates, author labels
  and timestamps.
- There are no accounts. Anyone with a board's link can open an unlocked
  board, so treat private board links like passwords. Optional locks require
  an access key for writes, or for reads and writes.
- Board content is stored on Cloudflare and deleted after 30 days without
  activity. It is not used to train AI models.

See the [privacy policy](https://cnvs.app/privacy/) and
[terms](https://cnvs.app/terms/). For help, use
[support](https://cnvs.app/support/) or write to `support@coderai.dev`.
Developer documentation: <https://cnvs.app/docs/mcp/>.

## Install in Claude Code

```sh
claude plugin marketplace add CoderAI-dev/cnvs-claude-plugin
claude plugin install cnvs@cnvs
```

Inside a session the same steps are `/plugin marketplace add
CoderAI-dev/cnvs-claude-plugin` and `/plugin install cnvs@cnvs`. Start a new
session afterwards and ask Claude to create a board.

## License

MIT. See [LICENSE](./LICENSE).
