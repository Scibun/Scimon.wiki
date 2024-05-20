## Download via Lists

**To download files with local list**

```shell
paimon -r paimon.txt
```

**To download files with remote list**

```shell
paimon -r https://raw.githubusercontent.com/Ravenlib/Paimon/main/paimon.txt
```

<!--
To download files at Ravenlib list

```shell
paimon -r @kremilly/title-example
```
-->

## Some flags for use on Download list

To download files without skipping any, simply use the `--no-ignore` flag

```shell
paimon -r paimon.txt --no-ignore
```

To skipping all comments, simply use `--no-comments` flag

```shell
paimon -r paimon.txt --no-comments
```

To skipping readme file render, simply use `--no-readme` flag

```shell
paimon -r paimon.txt --no-readme
```
