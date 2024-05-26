## Macros

Macros, in a computing context, are predefined sequences of commands or instructions that are executed when the macro is called. They are used to automate repetitive tasks and simplify complex processes, turning multiple instructions into a single instruction or command.

Paimon supports the following macros:

* *debug*:  The `!debug` macro displays specific information to the user, making it invaluable when you need to relay details to the tool's user.

  ```shell
  This is a comment that is displayed with the debug !debug
  ```

## Comments

The tool recognizes any non-blank lines without identifiable URLs as comments and, by default, these lines are neither processed nor displayed to the user.