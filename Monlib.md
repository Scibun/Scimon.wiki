To publish new Monlib (*`under in development`*) list

```shell
paimon --file examples/paimon-example.txt --title "Example list" --privacy public --publish
```

Use `--options` flag for manage your settings

* *api_listsopen-env*: Use `open-env` for open the .env file

  ```shell
  paimon --options open-env
  ```
* *force-download-env*: Use `force-download-env` for reset your  .env file

  ```shell
  paimon --options force-download-env
  ```