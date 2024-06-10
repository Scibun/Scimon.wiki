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
```

Save this file in location:

| System  | Location                                                           |
| ------- | ------------------------------------------------------------------ |
| Linux   | `home/<YOUR_USERNAME>/.config/scimon/scimon.yml`                       |
| MacOS   | `/Users/<YOUR_USERNAME>/Library/Application Support/scimon/scimon.yml` |
| Windows | `C:\Users\<YOUR_USERNAME>\AppData\Roaming\scimon\scimon.yml`           |