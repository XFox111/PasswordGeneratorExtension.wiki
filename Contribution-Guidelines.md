Welcome, and thank you for your interest in contributing to this project!

There are many ways in which you can contribute, beyond writing code. The goal of this document is to provide a high-level overview of how you can get involved.

## Asking Questions
Have a question? Feel free to ask it on [GitHub Discussions board](https://github.com/XFox111/PasswordGeneratorExtension/discussions/new?category=q-a).

## Providing Feedback
Your comments and feedback are welcome.
You can leave your feedback on [GitHub Discussions](https://github.com/XFox111/PasswordGeneratorExtension/discussions) or you can leave a rated review on one of the following webstores:
- [Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/manimdhobjbkfpeeehlhhneookiokpbj)
- [Chrome Web Store](https://chrome.google.com/webstore/detail/jnjobgjobffgmgfnkpkjfjkkfhfikmfl)
- [Firefox Browser Add-ons](https://addons.mozilla.org/en-US/firefox/addon/easy-password-generator/)

## Reporting Issues
Have you identified a reproducible problem in the extension? Have a feature request? Here's how you can make reporting your issue as effective as possible.

### Look For an Existing Issue
Before you create a new issue, please do a search in [open issues](https://github.com/xfox111/PasswordGeneratorExtension/issues) to see if the issue or feature request has already been filed.

If you find your issue already exists, make relevant comments and add your [reaction](https://github.com/blog/2119-add-reactions-to-pull-requests-issues-and-comments). Use a reaction in place of a "+1" comment:

* 👍 - upvote
* 👎 - downvote

If you cannot find an existing issue that describes your bug or feature, create a new issue using the guidelines below.

### Writing Good Bug Reports and Feature Requests
File a single issue per problem and feature request. Do not enumerate multiple bugs or feature requests in the same issue.

Do not add your issue as a comment to an existing issue unless they are the same ones. Many issues look similar, but have different causes.

The more information you can provide, the more likely someone will be successful at reproducing the issue and finding a solution.

For your convenience, we've added issue templates to make easier for you to follow these guidelines. These are available in the [new issue section](https://github.com/XFox111/PasswordGeneratorExtension/issues/new/choose).

### Final Checklist
Please remember to do the following:
- [X] Search the issue repository to ensure your report is a new issue
- [X] Separate issues reports
- [X] Include as much information as you can to your report

Don't feel bad if the developers can't reproduce the issue right away. They will simply ask for more information!

### Follow Your Issue
Once your report is submitted, be sure to stay in touch with the devs in case they need more help from you.

## Contributing to codebase

> [!IMPORTANT]
> Whenever you want to contribute to the codebase, you should do it only after you got assigned on an issue

If you are interested in writing code to fix issues or implement new awesome features you can follow this guidelines to get a better result.

### Finding an issue to work on
Check out the [issues section](https://github.com/XFox111/PasswordGeneratorExtension/issues) for a list of all potential areas for contributions.

To improve the chances to get a pull request merged you should select an issue that is [labeled with the `help-wanted` label](https://github.com/XFox111/PasswordGeneratorExtension/issues?q=label%3A%22help+wanted%22). If the issue you want to work on is not labeled with `help-wanted`, you can start a conversation with the project maintainers asking whether an external contribution will be considered.

> [!IMPORTANT]
Just because an issue exists in the repository does not mean we will accept a contribution.

To avoid multiple pull requests resolving the same issue, make sure that you are assigned on the issue.

> [!WARNING]
> Avoid working on an issue that is not assigned to you (especially, when it is assigned to someone else!) We may reject these PRs!

### Setting up development environment

> [!NOTE]
> If you use Dev Containers or GitHub Codespaces, you can skip this section

#### Prerequisites

- [Node.js 20](https://nodejs.org/)
- [VS Code](https://code.visualstudio.com/) (optional, but strongly recommended)

> [!TIP]
> It is strongly recommended to use VS Code editor during development, since this repository comes with pre-defined rules, extensions and other features for the VS Code that will significantly simplify development process.

#### Target browsers

- [Mozilla Firefox](https://www.mozilla.org/firefox/new/)
- [Google Chrome](https://www.google.com/chrome/)
- [Microsoft Edge](https://www.microsoft.com/edge)

### Development

Once you have cloned the repository you can execute following commands:

> [!TIP]
> If you use VS Code, you can use pre-defined tasks to run most of required actions (`F1` -> `Tasks: Run Task`)

| Name | Default | Chrome | Firefox | Edge |
| --- | --- | --- | --- | --- |
| 1. Install dependencies | `npm install` | N/A | N/A | N/A |
| 2. Dev (debug in browser with live updates) | `npm run dev` (Chrome) | `npm run dev:chrome` | `npm run dev:firefox` | `npm run dev:edge` |
| 3. Build | `npm run build` (Chrome) | `npm run build:chrome` | `npm run build:firefox` | `npm run build:edge` |
| 4. Create archive | `npm run zip` (Chrome) | `npm run zip:chrome` | `npm run build:firefox` | - |

> [!CAUTION]
`npm run dev:firefox` uses MV2 which is incompatible with some of used APIs (e.g. `browser.action`). When testing on Firefox it is recommended to use `npm run build:firefox` and then sideloading the extension.

> [!IMPORTANT]
Before debugging, you may need to set your browser binaries location, or otherwise configure debugging environment. Please refer to [web-ext.config.ts](https://wxt.dev/guide/directory-structure/web-ext-config.html) of the WXT framework for more details.

#### Sideloading

Before submitting your PR, make sure you have tested the final extension via sideloading.

You can find sideloading instructions in the project's [README](https://github.com/XFox111/PasswordGeneratorExtension/blob/main/README.md#sideloading-for-testing-purposes-only).

> [!IMPORTANT]
> Before submitting your PR, make sure you've tested the extension on both Firefox and at least one Chromium-based browser, since these browser have only partially compatible APIs. It is recommended to test the extension only on target browsers.

### Coding guidelines

Please refer to the [Code style guidelines](https://github.com/XFox111/PasswordGeneratorExtension/wiki/Code-style) to learn more about code formatting rules for this project.


### Minor contributions

#### Contributing to translations
If you want to help us to translate this extension into other languages, please follow these steps:

1. **Go to `locales` folder.**
1. **Choose a locale file that you will use as a base for your translation.**
1. **Duplicate selected file and rename it with appropriate [language code](https://developer.chrome.com/docs/extensions/reference/i18n/#supported-locales)** (e.g. if you were to add a French locale, the file and its path path would be: `locales/fr.yml`).
1. **Open the file in text editor and familiarize yourself with it's structure.**
1. **Translate text in file.** Make sure that you translate only necessary text (use other locale files as a reference on what you should translate). Do not translate anything else.
1. **Build and test the extension** to review your locale. This step is optional, but it will help you to catch all discrepancies and typos.
1. **Commit the changes and open a PR.**

> [!TIP]
> Try adapting text instead of just translating word-to-word. Some sentences don't make sense in one language, but do in others.

#### Spell check errors
Pull requests that fix typos are welcomed but please make sure it doesn't touch multiple feature areas, otherwise it will be difficult to review. Pull requests only fixing spell check errors in source code (not visible in UI) are not recommended.

> [!IMPORTANT]
> Whenever you want to contribute to the codebase, you should do it only after you got assigned on an issue

### Submitting pull requests
To enable us to quickly review and accept your pull requests, always create one pull request per issue and [link the issue in the pull request](https://github.com/blog/957-introducing-issue-mentions). Never merge multiple requests in one unless they have the same root cause. Be sure to follow our [Coding Guidelines](#coding-guidelines) and keep code changes as small as possible. Avoid pure formatting changes to code that has not been modified otherwise. Fill pull request content according to its template. Deviations from the template are not recommended.

### Development workflow

This section will give you an overview of the development process. Use this steps to understand what you need to expect and do.

1. New issue is created
1. Contributor is assigned to the issue
1. A fork or a dedicated branch is created for the issue
1. Changes to the codebase are made
1. PR into `next` branch is opened
1. PR passes reviews and CI checks
1. PR is merged into `next`
1. After some time `next` is merged into `main`
1. New release is created
1. The cycle repeats

## Thank You!

Your contributions to open source, large or small, make great projects like this possible. Thank you for taking the time to contribute.

## Attribution
These Contribution Guidelines are adapted from the [Contributing to VS Code](https://github.com/microsoft/vscode/blob/master/CONTRIBUTING.md)