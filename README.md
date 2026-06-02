# NotionSync for KOReader

**NotionSync** is a plugin for **KOReader** that synchronizes your book highlights and notes to a **Notion database**. Each book gets its own page with an inline annotations table — sortable, filterable, and visible directly on the page.

## Features

See Features and current version at original repository: [https://github.com/Erik262/notionsync.koplugin.git]


## FORK changes

This fork contains custom enhancements to optimize the sync layout in Notion:
- **Title Truncation:** The main `Text` property (title) is limited to 40 characters to keep the Notion database views neat and compact.
- **Full Text Column:** Added a dedicated `Quote` (Rich Text) column containing the entire unaltered highlight.
- **Colour Coding:** Added a `Colour` (Select) column that syncs the highlight color directly from KOReader to create filterable Notion tags.
- **Page Text Blocks:** Automatically appends the complete highlight text as a native paragraph block inside the page body below the inline database for easy copying and reading.

## Notion Setup

- See setup manual at original repository: [https://github.com/Erik262/notionsync.koplugin.git]
- Additional columns for this FORK below.

### Annotations Table (Auto-Created)

When you sync a book for the first time, the plugin automatically creates an inline **Annotations** database on the book's page with these columns:

| Column | Type | Description |
|--------|------|-------------|
| Text | Title | The highlighted text (first column, truncated to 40 chars). |
| Chapter | Text | Chapter name, if available. |
| Created | Date | When the highlight was created. |
| Note | Text | Your note on the highlight, if any. |
| Page | Number | Page number. |
| HighlightID | Text | Unique ID for sync tracking. |
| Quote | Text | Complete, unaltered highlight text. |
| Colour | Select | Name of the highlight colour as a filterable tag. |