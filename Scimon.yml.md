This file is used to configure the tool. Please use this default version in case you make any changes that cause issues.

```yaml
general:
  default_text_editor: 'notepad' # String (default: 'notepad')

ui:
  show_header: true # Boolean (valid values: 'true' or 'false'; default: 'true')

render_markdown:
  output_path: '{app_path}' # String (default: '{app_path}')
  overwrite: true # Boolean (valid values: 'true' or 'false'; default: 'true')
  mode: 'scimon' # String (valid values: 'scimon' and 'pure'; default: 'scimon')
  minify_html: true # Boolean (valid values: 'true' or 'false'; default: 'true')
  minify_extra_plugins: true # Boolean (valid values: 'true' or 'false'; default: 'true')

  load_js_cdn: # List
    - 'https://cdn.jsdelivr.net/npm/citation-js'
    - 'https://cdn.jsdelivr.net/npm/mathjax@3.2.2/es5/tex-mml-chtml.min.js'
    - 'https://cdnjs.cloudflare.com/ajax/libs/mermaid/10.9.0/mermaid.min.js'
    - 'https://addons.scibun.com/static/prism.js'
```

Save this file in location:

| System  | Location                                                           |
| ------- | ------------------------------------------------------------------ |
| Linux   | `home/<YOUR_USERNAME>/.config/Paimon/paimon.yml`                       |
| MacOS   | `/Users/<YOUR_USERNAME>/Library/Application Support/Paimon/paimon.yml` |
| Windows | `C:\Users\<YOUR_USERNAME>\AppData\Roaming\Paimon\paimon.yml`           |