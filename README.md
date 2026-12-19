# Screenplay → EPUB

A lightweight, standalone browser tool for turning HTML, plain-text and Fountain-style screenplays into reflowable EPUB 3 ebooks.

**Website:** https://128116.xyz/screenplay-to-epub/

## Features

- Import a locally saved HTML, TXT or Fountain file.
- Detect standard scene headings, character cues, dialogue, parentheticals and transitions.
- Build an EPUB with a clickable scene table of contents and reader-friendly screenplay formatting.
- Preview the extracted text and edit the book title, author and language before export.
- Process the source file and generate the EPUB on the client side, without an API or backend.

Scene detection is heuristic, so unusual screenplay formats should be checked against the original. The tool changes layout, not the wording of the extracted text.

## Usage

1. Open the website, or download and open `index.html` directly in a modern browser.
2. Save a screenplay webpage using your browser's Save Page As function, or prepare a plain text file.
3. Import the saved file and review the preview.
4. Edit the title and author if needed, then export EPUB.
5. Open the EPUB in a compatible ebook reader.

## Deployment

This is a single-file static application: the HTML includes the CSS and JavaScript. No build step, package manager or external JavaScript library is required. Serve the root directory via GitHub Pages (or any static hosting service).

## License

The application is distributed under the MIT License. The license applies to the software only; imported screenplays retain their own rights. Only convert content you are entitled to use.

## 中文说明

这是一个将本地 HTML / TXT / Fountain 剧本转换为 EPUB 的纯前端工具，适合在电子阅读器上精读剧本。支持标准场景标题识别、人物对白排版和可跳转场景目录。所有转换操作在浏览器中执行；不同来源的剧本格式可能影响自动识别，请先检查预览。
