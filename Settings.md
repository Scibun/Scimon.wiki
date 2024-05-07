## Open .env file

**To open .env file, simply use run:**

```shell
paimon --options open-env
```

### .env file locations in Operations Systems:

| System  | Location                                                           |
| ------- | ------------------------------------------------------------------ |
| Linux   | `home/<YOUR_USERNAME>/.config/Paimon/.env`                       |
| MacOS   | `/Users/<YOUR_USERNAME>/Library/Application Support/Paimon/.env` |
| Windows | `C:\Users\<YOUR_USERNAME>\AppData\Roaming\Paimon\.env`           |

### README file's locations in Operations Systems:

| System  | Location                                                           |
| ------- | ------------------------------------------------------------------ |
| Linux   | `home/<YOUR_USERNAME>/.config/Paimon/readme`                       |
| MacOS   | `/Users/<YOUR_USERNAME>/Library/Application Support/Paimon/readme` |
| Windows | `C:\Users\<YOUR_USERNAME>\AppData\Roaming\Paimon\readme`           |

### Environments of system

| Name           | Description                                                    |
| -------------- | -------------------------------------------------------------- |
| SMTP_SERVER    | Your SMTP server address                                       |
| SMTP_USERNAME  | Your username of SMTP server                                   |
| SMTP_PASSWORD  | Your password of SMTP server                                   |
| MONLIB_API_KEY | Your API key for access Monlib (*`Under in development`*) |