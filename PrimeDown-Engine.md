This macro is used when the list creator wants to write something about it. Its function is similar to the README in Git repositories. Everything between `!readme` and `!end_readme` should be written in markdown format so **Paimon** can render its content and save it to an HTML file.

> [!important]
> `README.html` output files can be accessed through a directory located in different locations depending on the operating system. Click [here](#standard-directory-where-readmehtml-files-are-generated) to find the directory location for your specific operating system.

## PrimeDown Engine

The **PrimeDown** engine now offers support for this:

> [!note]
> The code file that renders the `readme{}` block. You can find the source code [here](https://github.com/Ravenlib/Paimon/blob/main/src/syntax/readme_block.rs#L26).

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

### Extras features

> [!note]
> The code responsible for the macro's extra functionalities. You can find the source code [here](https://github.com/Ravenlib/Paimon/blob/main/src/prime_down/pd_extras.rs).

* [QRCode](#qrcode)
* [Gist Embed](#gist)
* DocsSources
* Citations (Referencies)
* Licenses Detect

> [***Learn more***](#how-to-use-extras-features) about how to use Extras features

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

> [!note]
> Markdown flags alerts (!note, !important, !warning...) still not supported

> [!important]
> ***Never modify*** the files inside `static/` folder

## How to use Extras features

### QRCode

To generate a QR Code, you need this:

```markdown
[!paimon qrcode data="https://www.example.com", size=300]
```

> [!note]
> The parameter `data` receives your link; and the parameter `size` receives the size of image

### Gist

To added a Gist embed, you need this:

```markdown
[!paimon gist data="https://gist.github.com/kremilly/62ffe4841571d13bdbf099fd24264431"]
```

> [!note]
> The parameter `data` receives the link of your Gist

## Standard directory where README.html files are generated

| System  | Location                                                           |
| ------- | ------------------------------------------------------------------ |
| Linux   | `home/<YOUR_USERNAME>/.config/Paimon/readme`                       |
| MacOS   | `/Users/<YOUR_USERNAME>/Library/Application Support/Paimon/readme` |
| Windows | `C:\Users\<YOUR_USERNAME>\AppData\Roaming\Paimon\readme`           |