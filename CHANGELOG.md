# Changelog

## [0.1.2] - 2026-12-28

- A read that GitHub answers with a 500 or above, or whose connection fails, is asked again up to three times, after 1, 3 and 6 seconds, and the command says so. Before, a single 503 for one file ended it.
- When GitHub can't be reached at all, the command says so in one sentence, where it printed a stack trace. Still nothing is written before every file has arrived.

## [0.1.1] - 2026-12-07

The first version on npm, published by hand; 0.1.0 was never published, and its entry below is what 0.1.1 first brought to npm.

- On npm: the README and the usage text give the command as `npm create onlyworlds [folder]`, and with `--ref` as `npx create-onlyworlds [folder] --ref <tag>`. The note that the package was not published yet is gone.
- The README gains a Contributing section with the code of conduct.

## [0.1.0] - not published

- The command copies the World Starter at its newest release into a new folder, names the project after it, and prints the next three commands. Every file is checked against the release's own hash before anything is written; a folder that holds anything is left alone. `--ref <tag>` copies another release.
- A GitHub token in `GITHUB_TOKEN`, or else `GH_TOKEN`, signs the two reads of GitHub's API, for a network address that is over GitHub's 60 unsigned reads an hour (a CI runner, a shared office). The token goes to the API only, never to the host the files come from; a token GitHub refuses is named by its variable and never printed.
- `npm test` removes each temporary folder it makes when its test ends, so a run leaves nothing in the system temp folder.
- The next-step `cd` line gives a path with a space between double quotes as it is, so on Windows its backslashes are no longer doubled and the line is the command to type.
