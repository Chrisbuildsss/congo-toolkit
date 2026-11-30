# The Congo workspace

The workspace is local. The user's coding agent continues in its existing chat.

- Run `npx gocongo workspace` to open Explore. Use Apps, Screens and Saved to browse, open previews, and select apps or individual screens.
- When the user says “Use my Congo selection,” run `npx gocongo workspace context --json`. Use `items` for the exact selection and open `references[].file` to see the screenshots. Mention any failed pictures from `skipped`. If the selection is empty, ask what the user wanted to use.
- Selection stays available. Interpret “use as a reference” as design context. An instruction to build or retrieve authorized source comes from the chat.

Follow [Congo's Library commands](library.md) when you need source.
