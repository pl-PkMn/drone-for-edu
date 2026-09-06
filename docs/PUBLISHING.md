# Publishing this repository

This folder is prepared for a new GitHub repository. No repository has been created or pushed remotely by the packaging process.

## Before the first upload

Review [LICENSING.md](../LICENSING.md), add the actual project authors or maintainer identity when ready, and check the paper and any future photos for information you do not want public. The repository may describe unfinished development, but its readiness and missing data should remain explicit.

Use `drone-for-edu` as a suggested repository name. Suggested description:

> DIY 3-inch quadcopter for STEM education: STEP models, hardware documentation, Betaflight records, and experiment templates.

Suggested topics: `drone`, `quadcopter`, `stem-education`, `3d-printing`, `cad`, `betaflight`.

## Upload with Git

Create an empty repository under your own GitHub account. Leave its generated README, license, and gitignore options unchecked because this folder already contains the intended files. Replace `YOUR-USERNAME` and adjust the repository name below.

From a terminal opened **inside this `drone-for-edu` folder**:

```powershell
git init -b main
git add .
git status
git diff --cached --stat
git commit -m "Add initial Drone for Edu hardware and documentation"
git remote add origin https://github.com/YOUR-USERNAME/drone-for-edu.git
git push -u origin main
```

Inspect staged files before committing. Run initialization only for a new local repository; if one already exists, inspect its branch and remotes before adapting these commands. Configure Git identity and GitHub authentication if your local installation requests them.

Upload the contents of this folder as the repository root, rather than wrapping them in another `drone-for-edu` directory. Include the dotfiles and `.github` folder.

## Publish the Wiki separately

The `wiki/` folder is a version-controlled set of page templates. It does not automatically populate GitHub's Wiki tab. Follow the [Wiki publication instructions](../wiki/README.md) to copy the pages to the separate Wiki repository. GitHub documents this workflow in [Adding or editing wiki pages](https://docs.github.com/en/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages).

## Future releases

When a meaningful milestone is reached, update the changelog and status, record the hardware and configuration revisions, and tag the matching commit. Describe the checks actually passed and remaining limitations. A first development upload should not be labeled flight-tested or classroom-validated without the corresponding evidence.
