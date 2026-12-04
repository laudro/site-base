# Laudro site base

A plain restaurant website on the [Laudro](https://laudro.app) API, built with Next.js. The pages are semantic HTML with no CSS: they show all the data the API sends, and the design is yours. This is the source that `laudro init` copies into a new site.

## Start

Easiest, with the `laudro` CLI (it makes a demo restaurant and writes `.env.local`):

```sh
curl -fsSL https://developers.laudro.app/install.sh | sh
laudro auth login
laudro resto create --demo   # prints the restaurant id
laudro init my-site --resto <id>
```

Or click **Use this template** on GitHub, then copy `.env.example` to `.env.local` and fill it in. Then:

```sh
pnpm install
pnpm dev   # http://localhost:3210
```

`AGENTS.md` has the rules for a coding agent. Docs: https://developers.laudro.app/docs/get-started

## Contributing

Issues and pull requests are welcome. See [CONTRIBUTING.md](https://github.com/laudro/.github/blob/main/CONTRIBUTING.md). Run `pnpm lint`, `pnpm typecheck`, `pnpm test` and `pnpm build` before you open a pull request. A change that sites can use bumps `version` in `package.json` and adds a `CHANGELOG.md` section; the merge then makes a tag.

## License

MIT-0 (MIT No Attribution). Your site may use this code with no notice. See [LICENSE](LICENSE).
