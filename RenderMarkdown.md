## Introduction

> [!important]
> ***Never modify the file static/templates/render.html***

The [**RenderMarkdown**](https://github.com/Ravenlib/Paimon/blob/main/src/render/render_markdown.rs) engine now offers support for this:

* Headers (h1, h2, h3, h4, h5, h6)
* Links
* Bold
* Italic
* Strikethrough
* Images
* Tables
* Blockquotes
* Task list
* Unordered List
* Ordered List
* Code inline
* Code block (with syntax highlight)
* MathJax formulas
* Mermaid diagrams
* HTML tags

[**Extras**](https://github.com/Ravenlib/Paimon/blob/main/src/render/render_extras.rs) (only on Paimon): 

* QRCode
* [Gist](https://gist.github.com) Embed
* DocsSources

[**Learn more**](#how-to-use-extra-features) about how to use Extra features

<details>
  <summary>File formats listed as documents by DocsSources:</summary>
  <ul>
    <li>.pdf</li>
    <li>.doc</li>
    <li>.docx</li>
    <li>.epub</li>
    <li>.mobui</li>
    <li>.rst</li>
    <li>.yml</li>
    <li>.yaml</li>
    <li>.toml</li>
    <li>.json</li>
    <li>.7z</li>
    <li>.zip</li>
    <li>.rar</li>
    <li>.tar</li>
    <li>.tar.gz</li>
    <li>.gz</li>
    <li>.bin</li>
    <li>.img</li>
  </ul>
</details>

<details>
  <summary>Third-party libraries loaded on README file rendered:</summary>
  <ul>
    <li><a href="https://www.mathjax.org/">MathJax.js</a></li>
    <li><a href="https://mermaid.js.org/">Mermaid.js</a></li>
    <li><a href="https://prismjs.com/">Prism.js</a> (and support for some programming languages)</li>
  </ul>
</details>

## How to use Extra features

Soon...

> [!note]
> Markdown flags alerts (!note, !important, !error...) still not supported