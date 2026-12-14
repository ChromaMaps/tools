# ChromaMaps tools

The index of every ChromaMaps tool, served by GitHub Pages at https://chromamaps.github.io/tools/.

The page (`index.html`) builds itself from `tools.json`. To add or change a tool, edit `tools.json` only.

## Add a tool

1. Add an icon to `icons/`: a 24×24 SVG with a cream line (`#f3ebe4`) and an optional copper accent (`#e08a6a`). It sits on a slate tile. Copy an existing icon as a start. With no icon, `icons/default.svg` is used.
2. Add an entry to `tools` in `tools.json`:

```json
{
  "name": "New Tool",
  "section": "tools",
  "kind": "Short subtitle",
  "description": "One or two sentences on what it does.",
  "tags": ["Tag one", "Tag two"],
  "filters": ["field"],
  "keywords": "extra search words",
  "icon": "icons/new-tool.svg",
  "url": "https://chromamaps.github.io/new-tool/",
  "repo": "https://github.com/ChromaMaps/new-tool"
}
```

3. Commit and push. Pages updates in about a minute.

## Fields

| Field | Required | Meaning |
|---|---|---|
| `name` | yes | Card title |
| `section` | yes | `id` of a section in `sections` (`apps`, `tools`, `sims`) |
| `kind` | yes | Subtitle under the name |
| `description` | yes | Card text |
| `filters` | no | `id`s from `filters`, for the filter buttons |
| `tags` | no | Small grey labels |
| `keywords` | no | Extra words for search |
| `icon` | no | Path to the icon |
| `url` | no | Live page. Shows the **Open** button |
| `repo` | no | GitHub repo. Shows the **Source** button |
| `links` | no | Extra buttons: `[{ "label": "...", "url": "..." }]` |
| `status` | no | `dev` or `soon` shows a status dot; leave out when live |
| `statusText` | no | Status label, such as `In development` |
| `featured` | no | `true` for the large card at the top of its section |
| `hidden` | no | `true` keeps the entry in the file but off the page |

Add a section or filter button by adding to `sections` or `filters`.
