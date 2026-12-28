# Introduction

This page describes how to contribute to this project and what workflow we recommend to speed up contributions.

## Coloring

> Prerequisites:
> - **extensions**: [Highlight extension](https://marketplace.visualstudio.com/items?itemName=fabiospampinato.vscode-highlight)
> - **understanding**: [regular expressions](https://www.regular-expressions.info/quickstart.html)

Want to improve how documentation or code itself is colored? Then install all required extensions from above and go to `./vscode/settings.json` file from this repository. To add new coloring rules add them to the end of `highlight.regexes` key.

- Code coloring **should not be a replacement for an existing theme**, it should accompain it adding highlights for such things like documentation words and special custom keywords implemented by EPF framework for its commands.
- Coloring should not be used to highlight error or mistakes made in the code despite it being technically possible.
- Spacing should be reluctant meaning that it should not affect how coloring is performed. Again, all errors are caught by other methods explained below (see [Linting](#linting)).

## Linting

### Regex-based

> Prerequisites:
> - **extensions**: [Dryer Lint extension](https://marketplace.visualstudio.com/items?itemName=pwintz.dryer-lint)
> - **understanding**: [regular expressions](https://www.regular-expressions.info/quickstart.html)

Want to improve how our code is linted? Then install all required extensions from above and go to `./vscode/settings.json` file from this repository. To add new rules either add them one of existing sections like `EPF documentation formatting` to, or start a new one.

- Regex code linting is done via JavaScript-based regular expressions and should be line oriented. We catch rather simple mistakes via it without deep code analysis as regular expressions are not for that.
- Such a linting should never be a replacement for full-fledged library focused LSP, which is currently doesn't exist but might be developed.
- Regular expression linting should never be removed and always be present even if LSP overlaps with some of its features to allow people who don't know how to write LSPs contribute in linting process quicker.

### LSP-based

Made LSP should work on top of Bash LSP one and provide library-specific diagnostics. Currently we haven't deciced what requirements it should conform to, but might later when we begin its development.

## Snippets

> Prerequisites:
> - **understanding**: [snippets](https://code.visualstudio.com/docs/editing/userdefinedsnippets)

Want to speed up code typing by implementing snippets? Then here you go.

- Snippets should be used to speed up writing function calls or custom syntax implemented by library, not a general purpose program calls like `jq` or `awk`.
- Each snippet should be triggered by the complete function name or collection of first letters of it. For example snippet for `is_raw_boolean_value` should have two triggers:
  - `is_raw_boolean_value`
  - `irbv` (**i**s **r**aw **b**oolean **v**alue)
- Snippet documentation always should be one of:
  - `{function} call`, where `{function}` is a library function
  - `{construct} usage`, where `{construct}` is library special syntax

## Support in other editors

We don't officially support other editors either actively or none at all. All our edits regarding tooling are Visual Studio Code-first. If you are a contributor who prefers other editors you always can add that editor configuration to this repository to let you and other program quicker using editor of your preference. And it's completely your responsibility to provide valid edits.

However, we might expose Visual Studio Code configurations to other editors via custom scripts not targetting specific editor. For instance, we may implement a script which does the same thing effectively what Dryer Linter does but outputs in a simple parsable output which can be injected into Vim/Emacs to the same diagnostics we have in Visual Studio Code with extensions installed.
