# About (author profile info)

## Display name

A human-friendly name to show instead of the shortname (`@cinn`).

`/about/~@cinn.bmxtgzizm62a5emwygayfomzs4z3wwe2y6wvhybkz6dgjm7smxfqa/name` --> `Cinnamon`

A single line of UTF-8 text with no formal length limit.  Input forms should not allow newlines (use `<input type=text>`).  Test your app with very long display names to make sure it doesn't break the layout.  This works well:

```css
.displayName {
    /* show text on one line, with ellipsis if too long */
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
}
```

# Lobby

Lobby posts form a basic single-threaded chatroom or guestbook.

`/lobby/~@cinn.bmxtgzizm62a5emwygayfomzs4z3wwe2y6wvhybkz6dgjm7smxfqa/1597335926372.txt`

Display them in sorted order by original timestamp (the timestamp from the path).

Posts can contain newlines `\n`.  Input forms should allow the insertion of newlines (use `<textarea>`), and posts should be rendered so that newlines are preserved.

Use CSS like this to show multiple lines with nice word-breaks:

```css
.multiLineLobbyPost {
    /* make sure text wraps inside its container */
    white-space: break-spaces;
    overflow-wrap: break-word;
    overflow: auto;
}
```

There's no length limit; if one is very long consider having a "click to read more" button to show the entire thing.

# Todo

Each todo is made of two documents: one for the label, and one for the checkbox state.

The label is a single line of UTF-8 text.

`/todo/1606780176966000-8898272/text.txt` --> `get apples`

`/todo/1606780176966000-8898272/isDone.json` --> `true` or `false`