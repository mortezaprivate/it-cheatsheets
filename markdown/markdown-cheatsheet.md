# Markdown (.md) Cheatsheet

## 1. Introduction

Markdown is a lightweight markup language used to format text using simple symbols and syntax.

Common uses include:
- GitHub documentation
- README files
- Technical documentation
- Project notes
- Code documentation
- IT cheatsheets

Markdown files use the `.md` file extension.

---

## 2. Headings

Use the `#` symbol to create headings.

```markdown
# Heading 1
## Heading 2
### Heading 3
#### Heading 4
##### Heading 5
###### Heading 6
```

The more `#` symbols you use, the smaller the heading.

---

## 3. Text Formatting

| Formatting | Markdown syntax | Result |
|---|---|---|
| Bold | `**Text**` | **Text** |
| Italic | `*Text*` | *Text* |
| Bold and italic | `***Text***` | ***Text*** |
| Strikethrough | `~~Text~~` | ~~Text~~ |
| Inline code | `` `code` `` | `code` |

Examples:

```markdown
**Important information**

*This is italic text.*

***Important and italic***

~~This text is removed.~~

Use the `ip addr` command.
```

---

## 4. Paragraphs and Line Breaks

Separate paragraphs using a blank line.

```markdown
This is the first paragraph.

This is the second paragraph.
```

To create a line break within a paragraph, end the line with two spaces before pressing Enter, or use an appropriate Markdown line break.

---

## 5. Lists

### Unordered lists

Use `-`, `*`, or `+`.

```markdown
- Networking
- Linux
- PowerShell
- Cybersecurity
```

### Ordered lists

Use numbers followed by a period.

```markdown
1. Install Kali Linux
2. Configure the network
3. Check the IP address
4. Test connectivity
```

### Nested lists

Indent sub-items using spaces.

```markdown
- Linux
  - Networking
  - File management
  - Permissions
```

---

## 6. Code Blocks

Code blocks are particularly useful for IT documentation.

Use three backticks before and after the code.

### Bash example

````markdown
```bash
ip addr show
ip route show
ping 8.8.8.8
```
````

### PowerShell example

````markdown
```powershell
Get-Process
Get-Service
Get-PSDrive
```
````

### Python example

````markdown
```python
print("Hello World")
```
````

### Other commonly used languages

| Language | Code block identifier |
|---|---|
| Bash | `bash` |
| PowerShell | `powershell` |
| Python | `python` |
| JavaScript | `javascript` |
| Java | `java` |
| C | `c` |
| C++ | `cpp` |
| SQL | `sql` |
| HTML | `html` |
| CSS | `css` |
| JSON | `json` |
| YAML | `yaml` |
| XML | `xml` |
| Plain text | `text` |

---

## 7. Tables

Tables are useful for command references, attributes and descriptions.

### Syntax

```markdown
| Command | Description |
|---|---|
| ip addr | Manage IP addresses |
| ip link | Manage interfaces |
| ip route | Manage routing |
```

### Example

| Command | Description |
|---|---|
| `ip addr` | Manage IP addresses |
| `ip link` | Manage interfaces |
| `ip route` | Manage routing |

### Text alignment

You can control the alignment of table columns.

```markdown
| Left | Centre | Right |
|:---|:---:|---:|
| Text | Text | Text |
| Text | Text | Text |
```

- `:---` = Left alignment
- `:---:` = Centre alignment
- `---:` = Right alignment

---

## 8. Links

Use links to direct readers to websites or other resources.

### Syntax

```markdown
[Link text](https://example.com)
```

### Example

```markdown
[GitHub Documentation](https://docs.github.com)
```

### Link to another file in your repository

```markdown
[Linux Networking](../linux/networking/ip-networking.md)
```

---

## 9. Images

Use the following syntax to display an image.

### Syntax

```markdown
![Image description](image-path.png)
```

### Example

```markdown
![Network Diagram](images/network-diagram.png)
```

The image path must point to an image accessible in your repository.

---

## 10. Checkboxes / Task Lists

Useful for tracking completed tasks and learning progress.

### Incomplete task

```markdown
- [ ] Learn Linux networking
- [ ] Practise PowerShell
- [ ] Learn Markdown
```

### Completed task

```markdown
- [x] Learn Linux networking
- [ ] Practise PowerShell
- [ ] Learn Markdown
```

### Result

- [x] Learn Linux networking
- [ ] Practise PowerShell
- [ ] Learn Markdown

---

## 11. Blockquotes

Use `>` to create a blockquote.

```markdown
> This is an important note.
```

### Example

> Always verify your network configuration after making changes.

---

## 12. Horizontal Lines

Use three hyphens, asterisks or underscores.

```markdown
---
```

Example:

Content above.

---

Content below.

---

## 13. HTML Inside Markdown

GitHub Markdown supports some HTML elements.

For example:

```html
<details>
<summary>Click to expand</summary>

This content is hidden until expanded.

</details>
```

You can use this to create expandable sections.

### Example

<details>
<summary>Additional Linux commands</summary>

```bash
ip addr show
ip link show
ip route show
```

</details>

---

## 14. Escaping Markdown Characters

Sometimes you want to display a Markdown symbol without activating its formatting.

Use a backslash `\` before the character.

### Example

```markdown
\*This will not be italicized\*
\# This will not be a heading
```

---

## 15. Useful GitHub Markdown Features

| Feature | Syntax | Purpose |
|---|---|---|
| Heading | `# Heading` | Create headings |
| Bold | `**Text**` | Emphasise text |
| Italic | `*Text*` | Italicise text |
| Inline code | `` `code` `` | Display commands |
| Code block | ` ```bash ` | Display code |
| Link | `[Text](URL)` | Insert links |
| Image | `![Alt](path)` | Display images |
| Checkbox | `- [ ]` | Track tasks |
| Blockquote | `> Text` | Highlight information |
| Table | `\| Column \|` | Organise information |
| Horizontal line | `---` | Separate sections |
| Expandable section | `<details>` | Hide/show content |

---

## 16. Recommended Structure for IT Cheatsheets

A consistent structure makes your technical documentation easier to read.

```markdown
# Topic Name

## 1. Introduction

Brief explanation of the topic.

## 2. Syntax

General command syntax.

## 3. Common Commands

| Command | Description |
|---|---|
| command1 | Description |
| command2 | Description |

## 4. Examples

```bash
example-command
```

## 5. Important Notes

- Note 1
- Note 2

## 6. Additional Resources

[Official Documentation](https://docs.github.com)
```

---

## 17. Markdown Best Practices

1. Use headings to organise information.
2. Keep heading levels in a logical order.
3. Use code blocks for commands and scripts.
4. Specify the programming language after opening backticks.
5. Use tables for command references.
6. Keep paragraphs short and readable.
7. Use links to reference official documentation.
8. Use consistent formatting throughout your repository.
9. Preview your Markdown before committing changes.
10. Give files descriptive names using lowercase and hyphens.

---

## 18. Useful Learning Resources

- [GitHub Markdown Documentation](https://docs.github.com/en/get-started/writing-on-github)
- [GitHub Basic Writing and Formatting Syntax](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github)
- [Markdown Guide](https://www.markdownguide.org/basic-syntax/)
- [Markdown Guide – Extended Syntax](https://www.markdownguide.org/extended-syntax/)

---

**Remember:** Markdown is about presenting information clearly. You don't need to memorise every syntax. Practise using the features while writing your own documentation.
