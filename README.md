# My LeetCode Solutions

A personal Jekyll site for tracking LeetCode interview prep — organized by topic and pattern, with the approach, complexity, and key takeaways for each problem.

**Live site:** https://jithin2444183.github.io/leetcode-docs

---

## Project Structure

```
leetcode-docs/
├── _config.yml                       Jekyll config
├── _layouts/
│   └── problem.html                  Dark-themed layout for problem pages
├── _templates/
│   └── problem-template.md           Copy this when adding a new problem
├── arrays/
│   ├── index.md                      Topic landing page (problem list)
│   ├── two-sum.md                    One file per problem
│   └── contains-duplicate.md
└── index.html                        Home page (stats + searchable problem table)
```

Directories prefixed with `_` (`_layouts`, `_templates`) are not published to the site.

---

## Adding a New Problem

### 1. Copy the template

Copy `_templates/problem-template.md` into the appropriate topic folder and rename it using a URL-friendly slug:

```
_templates/problem-template.md  →  arrays/valid-anagram.md
```

If the topic folder doesn't exist yet, create it (e.g. `linked-lists/`) and add an `index.md` inside (model it after `arrays/index.md`).

### 2. Fill in the front matter

```yaml
---
layout: problem
title: "Valid Anagram — #242"
difficulty: Easy        # Easy | Medium | Hard  (optional)
pattern: Hash Map       # e.g. Two Pointer, Sliding Window  (optional)
---
```

- `layout: problem` is required — it loads the dark-themed layout.
- `difficulty` renders as a colored pill; omit it to hide.
- `pattern` renders as an orange badge; omit it to hide.

### 3. Write the content

Use plain markdown — the layout handles all the styling. Standard sections:

- `## Problem` — restate the problem + an example
- `## Approach` — explain the *why*
- `## Solution` — fenced code block (`` ```python ``) for syntax highlighting
- `## Complexity` — time/space table
- `## Key Takeaway` — `> blockquote` with the one-line lesson

All sections are optional. Delete the HTML comment block from the template.

### 4. Link the new problem

Two places to add a row:

**Topic index** (`<topic>/index.md`):

```markdown
| 242 | [Valid Anagram](./valid-anagram) | 🟢 Easy | Hash Map |
```

**Home page** (`index.html`) — inside the `<tbody>` of `#problems-table`:

```html
<tr>
  <td class="num">242</td>
  <td><a href="./strings/valid-anagram">Valid Anagram</a></td>
  <td><span class="pill easy">Easy</span></td>
  <td class="pattern-tag">Hash Map</td>
</tr>
```

Also bump the stat counts in the Stats section of `index.html`.

### 5. Commit and push

```bash
git add -A
git commit -m "Add #242 Valid Anagram"
git push
```

GitHub Pages auto-deploys within a minute or two.

---

## Local Preview

```bash
bundle install        # one-time
bundle exec jekyll serve
```

Open `http://localhost:4000`.

---

## Features

- **Custom dark layout** for problem pages with gradient titles, code-block traffic-light dots, and Rouge syntax highlighting
- **Searchable problem table** on the home page — press `/` to focus search, `Esc` to clear
- **Difficulty pills** color-coded green / yellow / red
- **Responsive** — usable on mobile
