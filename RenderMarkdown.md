> [!important]
> ***Never modify the file templates/render.html***

The **RenderMarkdown** now offers support for this:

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
* DocsSources (EXCLUSIVE)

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

Third-party ibraries loaded on README file rendered:

* [MathJax.js](https://www.mathjax.org/)
* [Mermaid.js](https://mermaid.js.org/)
* [Prism.js](https://prismjs.com/) (and some programming languages support)

> [!note]
> Markdown flags alerts (!note, !important, !error...) still not supported