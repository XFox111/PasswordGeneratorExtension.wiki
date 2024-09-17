This article contains a set of rules and guidelines that you should follow when working on an issue.

There's not much rules here, but it is good to follow some of the key points:
- Indetation and spacing
	- **Use tabs**, not spaces.
	- Use LF file separators (UNIX style).
	- Separate logical blocks with empty lines
	- Separate block statements (if/else, try/catch, switch, etc.) with empty lines
	- Always place opening braces on a new line
	- Always place conditional statement on the a new line
- Always make sure that there's no ESLint warnings.
- Priorize readability over performance.
- More comments is better.

> [!TIP]
> This repository has additional configuration files that contain some formatting rules and recommended extensions for VS Code editor. So, it is recommended to use VS Code editor during the development, since in this case it will be easier to follow these guidelines.

## ESLint

This project uses ESLint to maintain key aspects of the code style. It runs in following cases:
- Project build (fails build if critical issues are found)
- Manual `npm run lint` command exectution
- [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint) extension for VS Code is installed
