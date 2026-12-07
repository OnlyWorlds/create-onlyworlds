# Changelog

## [0.1.1] - DATE

- On npm: the README and the usage text give the command as `npm create onlyworlds [folder]`, and with `--ref` as `npx create-onlyworlds [folder] --ref <tag>`. The note that the package was not published yet is gone.
- The README gains a Contributing section with the code of conduct.

## [0.1.0] - DATE0

- The first publish, by hand. Its README and usage text still give the command as `npx github:OnlyWorlds/create-onlyworlds [folder]`, which keeps working.
- The command copies the World Starter at its newest release into a new folder, names the project after it, and prints the next three commands. Every file is checked against the release's own hash before anything is written; a folder that holds anything is left alone. `--ref <tag>` copies another release.
- A GitHub token in `GITHUB_TOKEN`, or else `GH_TOKEN`, signs the two reads of GitHub's API, for a network address that is over GitHub's 60 unsigned reads an hour (a CI runner, a shared office). The token goes to the API only, never to the host the files come from; a token GitHub refuses is named by its variable and never printed.
- `npm test` removes each temporary folder it makes when its test ends, so a run leaves nothing in the system temp folder.
- The next-step `cd` line gives a path with a space between double quotes as it is, so on Windows its backslashes are no longer doubled and the line is the command to type.
