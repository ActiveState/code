# Contributing

Thanks for helping keep these recipes useful. Fixes to existing recipes are as 
welcome as new ones.

## Adding a recipe

1. Fork the repo and create a branch.
2. Add a folder under the language directory, e.g. 
`recipes/Python/<short_name>/`. Create the language folder if it doesn't exist.
3. Include a `README.md` describing what the recipe does, plus the source 
file(s).
4. Open a PR.

## Updating a recipe

Fork, edit, open a PR. For Python, target current Python 3 and say in the PR 
which version you tested with. Don't break a recipe on older Python 3 versions 
unless there's no alternative; if you must, add a comment showing how to do it 
on earlier versions. Python 2 compatibility isn't needed; older versions stay 
in the commit history. Note in the recipe README if behavior changed.

## Licensing

New contributions are licensed under the [MIT License](LICENSE.md). Legacy 
recipes keep the license in their own folder; don't relicense them. If your 
recipe uses a different license, include a `LICENSE` file in its folder.

## What we won't merge

- Bulk or AI-generated PRs that the author hasn't reviewed and tested
- Promotional links or spam
- New CI workflows or third-party GitHub Actions without an admin's approval

## Review

Every PR needs one approving review from a maintainer. See 
[GOVERNANCE.md](GOVERNANCE.md) for how decisions get made and how to become a 
maintainer. Be kind; see the [Code of Conduct](CODE_OF_CONDUCT.md).
