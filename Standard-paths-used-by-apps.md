# About (author profile info)

## Display name
A single line of UTF-8 text with no formal length limit:

`/about/~@cinn.bmxtgzizm62a5emwygayfomzs4z3wwe2y6wvhybkz6dgjm7smxfqa/name`

# Lobby

Lobby posts form a basic single-threaded chatroom or guestbook.  They can contain newlines which should be rendered (not all run together into a single line).

`/lobby/~@cinn.bmxtgzizm62a5emwygayfomzs4z3wwe2y6wvhybkz6dgjm7smxfqa/1597335926372.txt`

Use CSS like this to show multiple lines with nice word-breaks

```css
.preserveAndWrapMultiLineText {
    /* make sure text wraps inside its container */
    white-space: break-spaces;
    overflow-wrap: break-word;
    overflow: auto;
}
```