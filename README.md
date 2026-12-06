# My Markdown Notes

I practiced Markdown with GitHub Skills, and here's my understanding.

Tip: on GitHub, click the **Preview** tab before you commit to see how your Markdown will look.

## Headings

Headings give your page a structure, like a title and sections. The more `#` symbols you use, the smaller the heading gets.

```markdown
# Big heading
## Smaller heading
### Even smaller
```

Always leave a space after the last `#`, or it won't work.

## Bold and italic

Use these to make important words stand out. Bold is for strong emphasis, italic for a lighter touch.

```markdown
**bold**
*italic*
```

## Lists

Lists keep related things together so they're easy to scan. Use bullets when the order doesn't matter, and numbers when it does, like steps.

```markdown
- Python
- Git and GitHub
- CustomTkinter

1. Make a branch
2. Commit a change
3. Open a pull request
```

A dash makes a bullet. A number and a dot makes a numbered list.

## Links

Links let readers click through to another page. This is the part I found hardest: square brackets hold the words people see, round brackets hold the address, and there is no space between them.

```markdown
[My GitHub profile](https://github.com/SoniaP-Tech-creator)
```

## Code

Code formatting shows code exactly as typed, in a different font, so it's easy to tell apart from normal text. Wrap a short bit in single backticks, like `print("hello")`. For a bigger piece, use a block: three backticks above and below, with the language after the first three so it gets colored.

````markdown
```python
print("Hello, world!")
```
````

## Tables

Tables organise information in rows and columns, which is handy for comparing things side by side. The row of dashes under the first row is what makes it a table.

```markdown
| Project                  | Built with    |
|--------------------------|---------------|
| Movie booking calculator | CustomTkinter |
```

## Task lists

Task lists are checklists. A filled box `[x]` means done, and an empty one `[ ]` means still to do. They're good for tracking progress.

```markdown
- [x] Finished GitHub Skills: Introduction to GitHub
- [x] Made my profile README
- [ ] First open source contribution
```

## Mistakes I made

Knowing the common slip-ups saves time, so here are mine:

- Forgetting the space after `#` in a heading.
- Putting a space between `]` and `(` in a link.
- Leaving out `https://` at the start of a web address.
- Pressing Enter once and expecting a new paragraph. Leave a blank line instead.

## Keep learning

- [GitHub Skills](https://skills.github.com)
- [GitHub Docs: Basic writing and formatting syntax](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)
