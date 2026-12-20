# Team links

A shared link library for a team: one place to save, organize and find useful links instead of passing them around in chat.

It has a night-sky design: a drifting starfield with shooting stars, a glowing moon that counts your links, and a spark that flies into the list when you add a link.

## Features

- Add, edit and delete links, each with a title, a category and an optional note
- Links grouped by category, with category filters, search and sorting
- One-click copy, plus paste a link anywhere on the page to start adding it
- Works on phones, and keeps animations off for people who turn them off on their device

## How it runs

`index.html` is a single self-contained file built to run as a [Claude](https://claude.ai) artifact. It saves links with the artifact's shared database (`window.claude.use('db')`), so everyone who opens the artifact sees the same list.

If you open the file somewhere else, such as GitHub Pages or a local browser, the design loads but it shows a sign-in message instead of links, because that database isn't available there. To host it elsewhere, swap the few `db` calls (`collection('links').onSnapshot`, `doc(...).set`, `doc(...).delete`) for your own backend, for example Firebase or Supabase.
