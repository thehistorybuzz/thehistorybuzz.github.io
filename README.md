# The History Buzz website

**To add an essay:** open `write.html` on the live site, write, copy, and paste it into a new file here. Or tap **Add file → Create new file**, give it a name ending in `.md`, and start with:

    ---
    layout: essay
    title: "Your title"
    subtitle: "One line about it"
    author: "Your name"
    date: 2026-12-31
    image: taj-mahal.jpg
    caption: "Who made the picture, and where it is from"
    ---

    Your essay starts here. Leave an empty line between paragraphs.

- **Date:** always write it as year-month-day. The newest essay appears first.
- **Hide a draft:** add the line `published: false`.
- **Add a picture:** upload the file here first, then use its exact name.
- **Remove an essay:** delete its `.md` file.
- **Add a video:** in `index.html`, find `const V=[` and copy one line.
- **Weekly painting:** it changes by itself every Monday. The list is at the top of `paintings.html`, with instructions.
