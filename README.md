# TablePro Docs

Source of [docs.tablepro.app](https://docs.tablepro.app), built with [Mintlify](https://mintlify.com). The app lives in [TableProApp/TablePro](https://github.com/TableProApp/TablePro).

## Local preview

```bash
npm ci
npm run dev
```

Preview at `http://localhost:3000`.

## Checks

CI runs these on every pull request and every push to `main`. The last one also reads the app source, so it takes a checkout of it:

```bash
npm run validate
npm run broken-links
npm run a11y
python3 scripts/check-links.py --app ../TablePro
```

`python3 scripts/check-docs-against-source.py --app ../TablePro` runs every night against the app's `main` instead.

## Contributing

[AGENTS.md](AGENTS.md) explains how to change a page, for people and coding agents alike, and [STYLE.md](STYLE.md) how the pages should sound. If your change describes something new in the app, link the app's pull request and merge after it.

Report problems with the docs in [TablePro issues](https://github.com/TableProApp/TablePro/issues).

## Deployment

Mintlify deploys `main` through its GitHub app.

## History

This repository was split out of `docs/` in TableProApp/TablePro in October 2026 with its history kept. In commits from before the split, `#1234` refers to a pull request or issue in TableProApp/TablePro.

## License

The pages are covered by the [AGPLv3 license](LICENSE), like TablePro itself. The TablePro name and logo, including `logo/` and `favicon.png`, are trademarks of Ngo Quoc Dat and are not licensed under it. Screenshots of other products belong to their owners.
