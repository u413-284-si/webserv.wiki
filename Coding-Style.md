We use the coding style of webkit: [https://webkit.org/code-style-guidelines/](https://webkit.org/code-style-guidelines/) with a small adaption.

As an automatic linter we use clang-format, which uses a custom .clang-format file, located at root.

In the Makefile we have the target format, which searches for all .cpp and .hpp files and formats them.