<p align="center">
  <img src="https://raw.githubusercontent.com/readchek/chek.page/main/public/assets/logos/mark.svg" alt="Chek" width="80" height="80" />
</p>

<h1 align="center">Chek</h1>

<p align="center"><strong>Just one more chapter.</strong><br />The free, open-source reader for your books, comics and manga.</p>

<p align="center">
  <a href="https://apps.apple.com/us/app/chek-books-comics/id6761271144"><strong>Get it on the App Store</strong></a>
  ·
  <a href="https://github.com/readchek/app/releases/latest/download/chek-android.apk">Android, early beta</a>
  ·
  <a href="https://demo.chek.page">Try the demo</a>
  ·
  <a href="https://chek.page">chek.page</a>
  ·
  <a href="https://docs.chek.page">Docs</a>
  ·
  <a href="https://assets.chek.page/chek-promo-16x9.mp4">Watch the film</a>
</p>

Chek is a free, open-source reader for books, comics and manga on iPhone,
iPad, Android and the web. Open the files you own, or run your own library
server and read it on every device.

- **It works with nothing.** Open EPUB, PDF, CBZ and more, offline, with no
  account. The server is optional.
- **The server is yours.** One Docker command turns your folders into a
  private library, with your place kept in step between devices. It reads
  Komga and Kavita libraries too.
- **Extensions.** Small WebAssembly plugins teach the server to search and
  read a website. The public catalog starts with Pepper&Carrot and Project
  Gutenberg classics, and you can write your own.
- **It connects.** A documented API, OPDS for other reading apps, and an MCP
  server for Claude and Codex.
- **Quiet.** No ads, no analytics, no tracking.

Chek for Android is an early beta and needs testers. Chek is the successor
to Chibi Manga, rebuilt from the ground up.

## Repositories

| Repository | What it is |
| --- | --- |
| [app](https://github.com/readchek/app) | The Chek apps for iPhone, iPad and Android, and Chek on the web |
| [chek-reader](https://github.com/readchek/chek-reader) | The reading engine. A Swift package any app can use, for EPUB, PDF, comics, MOBI, FictionBook, text and Markdown |
| [chek](https://github.com/readchek/chek) | Chek server, a self-hosted library server in Rust, shipped as a Docker image |
| [extensions](https://github.com/readchek/extensions) | Official source extensions for Chek server, such as Pepper&Carrot and Project Gutenberg classics |
| [docs](https://docs.chek.page) | The documentation at [docs.chek.page](https://docs.chek.page): running your own server, its API, writing extensions and embedding Chek Reader |
| [chek.page](https://github.com/readchek/chek.page) | The website, with the privacy policy and support page |

## Report a problem

Problems with any part of Chek go to one place:
[readchek/chek issues](https://github.com/readchek/chek/issues/new/choose).
That covers the app, the web app, the server, the admin panel and extensions.
No GitHub account? Write to [support@chek.page](mailto:support@chek.page).
