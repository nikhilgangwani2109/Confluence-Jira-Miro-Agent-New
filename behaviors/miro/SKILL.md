---
name: miro
description: Turn files into polished Miro board content. Use when the user wants to create, publish, generate, or write up a Miro board, diagram, document, or table from documents — PDFs, Word docx, PowerPoint pptx, markdown, SQL, code, CSV, or images. Runs a clarifying interview about board, location, and outline before creating anything.
argument-hint: 'Attach the source files, e.g. /confluence-page-builder #file:report.md #file:deck.pptx and say the target is Miro'
---
<!-- bic:source=upload -->
# Publishing to Miro

Use this when the destination is Miro, alone or alongside Confluence. The interview,
approval gate, content fidelity, and write/delete policies are the same as for
Confluence — only the mechanics differ.

## Concept mapping

| Confluence | Miro |
|---|---|
| Space | Board (existing, named by the user, or a new one) |
| Parent page | Frame or area of the board; otherwise the board root |
| Page | A set of board items: document, diagram, table, or a mix |
| Draft | No equivalent — content is live immediately |
| `getContentFormatGuide` | The live Miro tool descriptions and parameter schemas |

## Rules

- **Discover tools first.** Miro's tool names and schemas change, and older tools
  (separate diagram, document, and context tools) have been replaced over time. Read
  the tools the server currently exposes and use those. Never call a name from memory.
- **Pick the item type from the content**, not from habit:
  - prose, specs, meeting notes → a document item
  - processes, flows, architectures, relationships, hierarchies → a diagram
  - tabular data, CSV, comparisons, trackers → a table
  - Use several item types on one board when the sources mix them.
- **Read the board before writing** to an existing one: get an overview of what is
  there, then place new items in empty space. Never overlap, cover, or move existing
  items.
- **Every item must come from the sources.** No invented nodes, edges, rows, or
  sentences. If a diagram would need an invented step, leave it out and report it.
- **Keep it legible.** Short labels on diagrams, one idea per item, split long
  documents by section rather than one huge item. Colour and structure follow the
  semantics in [design-system.md](./design-system.md) where the Miro tool allows it.
- **Images cannot be uploaded.** Leave a labelled placeholder note and report which
  file the user must drag onto the board and where.
- **No drafts.** Say clearly in the outline approval that the content appears on the
  board immediately, and recommend a new board when the user is unsure.

## Outline for Miro

Present the board plan instead of page sections: for each item, its type, its title,
and the source it comes from. Echo the destination in one line:

> Creating **<n> items** (<types>) on **<new board "<name>" | existing board
> "<name>">**, in **<frame or area>**.

Then wait for approval.

## Report

The board URL (a clickable link), whether the board was new or existing, each item
created with its type, placeholders the user must fill, and anything left out.
