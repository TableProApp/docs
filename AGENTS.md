# TablePro docs

The source of [docs.tablepro.app](https://docs.tablepro.app), built with Mintlify. The apps live in [TableProApp/TablePro](https://github.com/TableProApp/TablePro). The scripts here read their source and expect a checkout at `../TablePro`.

## Changing a page

This applies to every change: a new feature, a bug fix, a correction.

1. Find every page that mentions what changed. Search the whole repo, not only the page you have in mind.
2. Pick the one page that owns the subject. The others link to it.
3. Read the whole section, and the sections before and after it.
4. Check in the app's source what the app does now. Don't trust the old text.
5. Rewrite the section from the top, as if nobody had documented it before. Don't add a sentence to the old text. Cut or merge whatever the new version makes unnecessary.
6. Look at every image in the section. If the screen has changed, take the picture again, in light and dark.
7. Read the whole page once more as someone who has never seen the app.

A wrong number, name or link is the only thing you fix in place.

[STYLE.md](STYLE.md) describes how the pages sound. Read it before you write.

## Where things are

- `docs.json`: menu, redirects, theme. Every page belongs in the menu. Leave out a setting that only repeats Mintlify's default, and use Mintlify's own components instead of custom CSS or React.
- `mac/`, `windows/`, `linux/`, `ios/`: one guide per app. The same task has the same file name in each, such as `mac/edit.mdx` and `linux/edit.mdx`.
- `databases/`: one page per database.
- `account/` and `self-hosted/`: plans, sync, teams, privacy, and the server you run yourself. They're under Home in the menu.
- `developers/`: plugins, URL scheme and other ways to build on TablePro.
- `snippets/`: text that has to be identical on several pages.
- `images/`: screenshots, as `name.png` and `name-dark.png`.
- Visits are counted by PostHog without cookies (`integrations` in `docs.json`). Nothing ever sets the `cookies` key there: it keeps Mintlify's own analytics, which store a visitor ID, from loading. Don't add `.js` files. Mintlify loads them on every page.

If you move or remove a page, add a redirect in `docs.json`. The apps link to these pages.

The Windows app isn't released. Its pages start with the `windows-preview` snippet until it is.

## Checks

```bash
npm ci
npm run dev
npm run validate
npm run broken-links
npm run a11y
python3 scripts/check-links.py --app ../TablePro
python3 scripts/check-docs-against-source.py --app ../TablePro
```

The last one compares menu names, shortcuts, ports and versions with the app. It runs every night against the app's `main`, not on pull requests. When it fails, fix the page, or fix the script if the app moved a file it reads.

## Pull requests

- The title is `docs(<folder>): <description>`, or `ci:` and `chore:` for tooling. It becomes the commit.
- If the page describes an app change, link the app's pull request and merge after it.
- `changelog.mdx` has a short summary of every version in the app's `apple/CHANGELOG.md` and a link to its GitHub release, which lists every change. The app's release skill adds each new version.
