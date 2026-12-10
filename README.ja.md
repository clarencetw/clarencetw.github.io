# clarencetw.github.io

[English](README.md) | [繁體中文](README.zh-TW.md) | 日本語

![Repository Size](https://img.shields.io/github/repo-size/clarencetw/clarencetw.github.io)
![Last Commit](https://img.shields.io/github/last-commit/clarencetw/clarencetw.github.io)
![License](https://img.shields.io/github/license/clarencetw/clarencetw.github.io)
![Deploy to GitHub Pages](https://github.com/clarencetw/clarencetw.github.io/actions/workflows/deploy-site.yaml/badge.svg)
![Lighthouse CI](https://github.com/clarencetw/clarencetw.github.io/actions/workflows/lighthouse-ci.yaml/badge.svg)

Clarence の個人サイト、ポートフォリオ、技術ナレッジベースです。

このサイトは [Hugo](https://gohugo.io/) と [Toha](https://github.com/hugo-themes/toha) theme で構築されています。Backend engineering、LLM application、DevOps、Cloud / On-prem infrastructure、Network operations の経験を、繁體中文、English、日本語で紹介します。

Website: [clarence.tw](https://clarence.tw/)

## 構成

- `data/zh-tw`、`data/en`、`data/ja`: 多言語の homepage profile data。
- `content/posts`: 長めの技術記事。
- `content/notes`: 短めの技術メモ。
- `assets/images`: Hugo が処理する source images。
- `assets/styles/override.scss`: Toha theme の後に読み込む local visual overrides。
- `resume`: 復元した JSON Resume source、保守的な current draft、provenance notes。
- `layouts/partials/header.html`: local SEO metadata、`hreflang`、`llms.txt` discoverability、JSON-LD。
- `static/llms.txt`: AI / LLM crawler 向けの site guide。
- `.github/workflows`: GitHub Pages deployment、Lighthouse checks、scheduled theme updates。

## Local Development

Requirements:

- Hugo `0.170.0` 以上。CI と Netlify は現在 `0.172.0` に固定しています。Hugo は `0.170.0` で extended 版と LibSass を廃止しました。Sass は `npm ci` で入る `sass-embedded`（Dart Sass）でコンパイルするため、Hugo は `npm run dev` / `npm run build` 経由で実行するか、Dart Sass を自分で `PATH` に追加してください。
- Node.js `24.x`。
- Go `1.23` 以上。

Local versions を確認:

```bash
hugo version
node -v
npm -v
go version
```

macOS / Homebrew で Hugo が `0.170.0` より古い場合は更新します:

```bash
brew upgrade hugo
```

Install and run:

```bash
npm ci
npm run dev
```

Production build:

```bash
npm run build
```

Social preview image を再生成（`rsvg-convert` と ImageMagick が必要）:

```bash
npm run assets:og
```

Security audit:

```bash
npm run audit
```

Toha module を更新した後は、Hugo npm metadata を再生成してから install します。

```bash
npm run theme:update
```

## Maintenance

- Deploy 前に `npm run audit` が zero vulnerabilities であることを確認します。
- Dependabot が GitHub Actions、npm、Go module updates を追跡します。
- Scheduled theme update workflow は `dependencies/update-theme` から pull request を作成します。
- `package.hugo.json` は依存関係の再生成時に修正済み KaTeX のバージョン要件を保持し、ルートの npm override は Mermaid にも同じバージョンを適用します。依存関係の更新後に `npm run check` を実行します。GitHub Actions から Theme Update を手動実行することもできます。
- GitHub Pages は生成された `public` directory を `gh-pages` branch に公開します。
- GitHub Actions が Lighthouse の assertions を実行します。Netlify は同じ Hugo ビルドを使い、現在の Node.js と互換性のない旧 Lighthouse Build Plugin を使用しません。
- この repository の npm packages の多くは Toha Hugo module から `hugo mod npm pack` で生成されます。Toha の module metadata が更新されていない場合、manual major upgrade は避けます。
- Theme の npm packages は Hugo が生成する `packages/hugoautogen/package.json`（npm workspace）だけで宣言します。ルートの `package.json` には、このサイト固有の `@fontsource/mulish`、`katex`、`simple-icons`、`sass-embedded` だけを置きます。Theme packages をルートに戻すと、Hugo がルート側の古いバージョンをバンドルしてしまいます。
- ルートの `flat-cache` override は、theme の ESLint 8 ツールチェーン経由で入る `rimraf` / `glob`（GHSA-c6wh-w8c3-cv3g）を取り除くためのものです。Toha が `flat-cache@3` に依存しない ESLint へ移行したら削除できます。
- GitHub issue、pull request、commit の title は、change に対応する場合 English Conventional Commits を使います。description は繁體中文で記録します。

## SEO / AI crawler

- Hugo が `sitemap.xml` を生成し、`layouts/robots.txt` が sitemap と `llms.txt` entry point を公開します。
- `static/llms.txt` は Markdown で core pages、articles、notes、external profiles を整理します。
- `layouts/partials/header.html` は canonical、`hreflang`、`llms.txt` への `describedby` link、各ページの Markdown alternate、Open Graph image、Person / WebSite JSON-LD を出力します。
- `static/clarencetw-og.png`、`static/_headers`、`static/_redirects` は `static` mount で `public` root に公開されます。
- Hugo が3言語のプロフィール概要・記事・ノートを `index.md` として生成します。ページの Markdown link、または URL の末尾に `index.md` を追加して閲覧できます。追加の依存関係や server functions を持たない静的サイトです。
- Content Signals は検索と AI input を許可します（`search=yes, ai-input=yes`）。学習用途の希望は未指定です。`Link` headers で `/llms.txt` を公開します。`Accept: text/markdown` の自動変換は、対応プランの [Cloudflare Markdown for Agents](https://developers.cloudflare.com/fundamentals/reference/markdown-for-agents/) で有効にできます。直接の Markdown URL はこの機能を必要としません。

## Vercel

- Project name: `clarence-tw`。
- Framework preset: `Hugo`。
- Install command: `yum install golang -y && npm ci`。
- Build command: `npm run build`。
- Output directory: `public`。
- Required environment variables: `HUGO_VERSION=0.172.0`、`NODE_VERSION=24`、`GO_VERSION=1.23.0`。
- `vercel.json` で deploy settings、security headers、`gh-pages` ignore command を repository 内に固定します。
- `static/vercel.json` は `gh-pages` branch に公開されるため、GitHub Pages output が Vercel deployment を起動しても build を skip します。`gh-pages` は静的出力で、`package-lock.json` がないため `npm ci` を実行しません。

## Cloudflare Pages

- Build system: Pages v3 を使い、build image の default に依存せず environment variables で必要な versions を固定します。
- Build command: `npm run build`。Cloudflare Pages は build command の前に `package-lock.json` から dependencies を自動 install します。install まで手動管理したい場合のみ、`SKIP_DEPENDENCY_INSTALL=1` と `npm ci && npm run build` を使います。
- Output directory: `public`。
- `.node-version` で Node.js `24` を固定し、Cloudflare Pages の v2 build image が既定の Node.js 18 を使わないようにします。
- Production と Preview environment variables は揃えます: `HUGO_VERSION=0.172.0`、`GO_VERSION=1.23.0`、`NODE_VERSION=24`、`HUGO_ENV=production`。
- Production branch: `master`。
- Preview branch control: Custom branches を使い、Include `*`、Exclude `gh-pages`。GitHub Pages の static output branch を source として再 build しないようにします。

## License

This repository is licensed under the [Apache License 2.0](LICENSE).
