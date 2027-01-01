# Pet-Fed/.github

This repository holds the organisation-wide rules (`CONTRIBUTING.md`) and the public profile
page of the **Pet-Fed** GitHub organisation, the page anyone sees at
[github.com/Pet-Fed](https://github.com/Pet-Fed): what Pet Fed and Flying Fur are, the
products the team builds, and how to get in touch.

It contains no code, no automated workflows and no issue or pull request templates.
`CONTRIBUTING.md` is the one file other repositories rely on: GitHub shows it in every
Pet-Fed repository that has no `CONTRIBUTING.md` of its own.

## What is inside

| Path | What it is |
| --- | --- |
| `profile/README.md` | The organisation profile page. GitHub shows this file on the organisation's home page. |
| `profile/assets/banner.png` | The Pet Fed banner at the top of the page. |
| `profile/assets/petfed/` | Pictures for the Pet Fed section: the app (`mascot.png`), admin console (`rewards.png`) and merchant dashboard (`indie.png`). |
| `profile/assets/flying-fur/` | The Flying Fur banner and the pictures for its three cards (`doorstep.png`, `care.png`, `booking.png`). |
| `profile/assets/icons/` | Small line icons beside the section headings: `paw`, `build`, `stack`, `contact` and `heart`. |
| `README.md` | This guide. It is not shown on the profile page. |
| `CONTRIBUTING.md` | The rules every Pet-Fed project follows, including how cloud resources are named. |

## Who sees it

This repository is **public**, and so is the profile page. Everyone on the internet can
read it, including people outside Pet Fed. Keep it to things that are fine to share
publicly: no passwords, keys, customer details, internal links or unreleased plans.

## How to change the profile safely

1. Edit `profile/README.md`. It is written in Markdown with a little HTML for the centred
   layout and picture cards; copy an existing block when adding something new so the
   style stays consistent.
2. Put new pictures in `profile/assets/` (in the `petfed` or `flying-fur` folder) and refer
   to them with a relative path such as `assets/petfed/new-picture.png`. Keep images under
   about 500 KB so the page loads quickly.
3. Before removing a picture or icon, search `profile/README.md` for its file name to make
   sure the page no longer uses it.
4. Preview the file on GitHub (the Preview tab while editing) before saving, then open
   [github.com/Pet-Fed](https://github.com/Pet-Fed) to check the result.

## Organisation-wide files

GitHub lets this repository supply default files for every Pet-Fed repository that does not
have its own. `CONTRIBUTING.md` is the only one so far. Others, for example issue and pull
request templates (in a `.github/` folder here), `SECURITY.md` or reusable GitHub Actions
workflows, can be added the same way. List any new one in the table above so everyone knows
other repositories rely on it.
