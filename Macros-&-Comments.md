## Macros

Macros, in a computing context, are predefined sequences of commands or instructions that are executed when the macro is called. They are used to automate repetitive tasks and simplify complex processes, turning multiple instructions into a single instruction or command.

Paimon supports the following macros:

* *ignore*: When utilizing the `!ignore` macro, a user can specify certain URLs that they wish to bypass during the operation. For instance, if a software tool is tasked with scanning a list of URLs for updates or changes, by adding a specific URL next to the `!ignore` directive, that URL will be omitted from the scanning process.

  ```shell
  https://example.com/file.pdf !ignore
  ```
* *debug*:  The `!debug` macro displays specific information to the user, making it invaluable when you need to relay details to the tool's user.

  ```shell
  This is a comment that is displayed with the debug !debug
  ```

* *path*: This macro `!path` is solely used to specify the folder where files should be downloaded.

  ```shell
  output/ !path
  ```
* *readme*:  This macro is used when the list creator wants to write something about it. Its function is similar to the README in Git repositories. Everything between `!readme` and `!end_readme` should be written in markdown format so Paimon can render its content and save it to an HTML file. See this [link](https://github.com/Ravenlib/Paimon/wiki/Readme-macro-features) for learn features of `RenderMarkdown`

## Comments

The tool recognizes any non-blank lines without identifiable URLs as comments and, by default, these lines are neither processed nor displayed to the user.