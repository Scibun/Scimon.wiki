## Download via Lists

**To download files with local list**

```shell
paimon -r paimon.txt
```

**To download files with remote list**

```shell
paimon -r https://raw.githubusercontent.com/Ravenlib/Paimon/main/paimon.txt
```

To download files at Ravenlib list

```shell
paimon -r @kremilly/title-example
```

## Some flags for use on Download list

To download files without skipping any, simply use the `--noignore` flag

```shell
paimon -r paimon.txt --noignore
```

To skipping all comments, simply use `--no-comments` flag

```shell
paimon -r examples/paimon-example.txt --no-comments
```
