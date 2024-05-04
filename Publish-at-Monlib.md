> [!important]
> This is feature is under development, then, that is not currently avaliable

To publish new Monlib list

```shell
paimon --file examples/paimon-example.txt --title "Example list" --privacy public --publish
```

Use `--options` flag for manage your settings

* *open-env*: Use `open-env` for open the .env file

  ```shell
  paimon --options open-env
  ```
* *force-download-env*: Use `force-download-env` for reset your  .env file

  ```shell
  paimon --options force-download-env
  ```