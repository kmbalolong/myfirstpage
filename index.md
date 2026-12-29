hello world!

# Markdown Cheat Sheet Template

## 1. Headings
# H1 (Title)
## H2 (Major Section)
### H3 (Subsection)
#### H4 (Sub-subsection)
##### H5 (Minor Heading)
###### H6 (Smallest Heading)

---

## 2. Text Emphasis
* **Bold text:** `**bold**` or `__bold__`
* *Italic text:* `*italic*` or `_italic_`
* ***Bold & Italic:*** `***bold and italic***`
* ~~Strikethrough:~~ `~~strikethrough~~`
* `Inline code:` `` `inline code` ``
* ==Highlight:== `==highlight==` *(supported in select editors like Obsidian)*
* Subscript / Superscript: `H~2~O` / `X^2^` *(extended syntax)*

---

## 3. Lists
### Unordered List
- Item 1
- Item 2
  - Nested item 2a (indent with 2 or 4 spaces)
  - Nested item 2b
- Item 3

### Ordered List
1. First item
2. Second item
   1. Nested numbered item
   2. Another nested item
3. Third item

### Task List (Checkboxes)
- [x] Completed task
- [ ] Incomplete task
- [ ] Task with **formatting** or a [link](https://example.com)

---

## 4. Links & Images
* **Inline Link:** `[Link Text](https://example.com)`
* **Link with Hover Title:** `[Link Text](https://example.com "Hover Title")`
* **Reference Link:** `[Link Text][ref-id]` (define `[ref-id]: https://example.com` at the bottom)
* **Automatic URL:** `<https://example.com>`
* **Image:** `![Alt text describing image](path/to/image.jpg)`
* **Linked Image:** `[![Alt text](path/to/image.jpg)](https://example.com)`

---

## 5. Blockquotes & Callouts
> Single-line blockquote.
>
> Multi-paragraph blockquote.
>> Nested blockquote.

> [!NOTE]
> GitHub-style alert/callout (also supports `[!TIP]`, `[!IMPORTANT]`, `[!WARNING]`, `[!CAUTION]`).

---

## 6. Code Blocks
Use triple backticks (```` ``` ````) with an optional language identifier for syntax highlighting:

```python
def greet(name):
    return f"Hello, {name}!"
```

---

## 7. Tables
Use pipes (`|`) and hyphens (`-`) to build tables, and colons (`:`) to align text:

| Left-Aligned | Center-Aligned | Right-Aligned |
| :--- | :---: | ---: |
| Row 1, Col 1 | Row 1, Col 2 | $10.00 |
| Row 2, Col 1 | Row 2, Col 2 | $25.50 |

---

## 8. Footnotes & Collapsible Sections
Here is a sentence with a footnote.[^1]

[^1]: This is the footnote text placed anywhere in the document.

<details>
<summary>Click to expand collapsible section (HTML)</summary>

Hidden content goes here. Leave a blank line after `<summary>` for Markdown formatting to render inside.
</details>

---

## 9. Escaping Characters
... (4 lines left)
