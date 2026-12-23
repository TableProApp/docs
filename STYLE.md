# How we write

Write the way you'd explain TablePro to a colleague sitting next to you. They're smart, they're in the middle of something, and they don't know the app yet.

These pages have the sound we want. Read one before you start:

- `mac/quickstart.mdx` for a guide
- `mac/browse.mdx` for a feature
- `databases/postgresql.mdx` for a database

## The page

Start with what the reader came to do. Say how to do it, then what they'll see. Put the easiest way first.

Use headings that name a task or a problem, such as "Sort the rows" or "Connection refused". If someone searches for an error, the heading should be the error.

Leave things out. A page doesn't have to mention every button on the screen. Keep a detail if someone would get stuck without it, or lose data, money or privacy. Otherwise trust the app to explain itself.

Say why when the reason isn't obvious. One sentence is usually enough.

## The words

Talk to the reader as "you", and use contractions. Use the word people say, not the word in the code.

Use one example through the whole page. For SQL databases that's the music store that comes with the app, so readers can try it themselves.

Write the names of buttons and menus exactly as the app shows them, in bold: **File > New Connection…**. Shortcuts go in backticks: `Cmd+Enter`.

If something only works sometimes, say when: "If the table has no primary key, …".

Don't describe what TablePro will do some day, and don't describe behavior you haven't checked.

Don't name other database apps, except where people import from them.

## Pictures

Add a picture where words alone would leave someone hunting around the screen, and put it right after the step it shows. Plenty of pages don't need one.

Take it from a real build with sample data, in light and dark:

```mdx
<Frame caption="The green check mark means it worked">
  <img className="block dark:hidden" src="/images/connection-test.png" alt="The connection form with a green check mark next to Test Connection" />
  <img className="hidden dark:block" src="/images/connection-test-dark.png" alt="The connection form with a green check mark next to Test Connection" />
</Frame>
```

The `alt` text says what's in the picture, for people who can't see it. Never use a picture that shows a real person's data.

## Warnings

Use a warning box only when someone could lose data, money or access. One on a page is normally plenty.
