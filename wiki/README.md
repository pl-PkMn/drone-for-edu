# GitHub Wiki templates

The pages in [pages/](pages/) are a starting point for the project's GitHub Wiki. They combine confirmed context with explicitly unfinished build and learning records. Edit `TODO` fields from actual evidence and remove template notes only when a page is complete.

## Included pages

- [Home](pages/Home.md)
- [Project overview](pages/Project-Overview.md)
- [Hardware and CAD](pages/Hardware-and-CAD.md)
- [Printing and assembly preparation](pages/Printing-and-Assembly-Preparation.md)
- [Assembly and inspection](pages/Assembly-and-Inspection.md)
- [Betaflight configuration](pages/Betaflight-Configuration.md)
- [Testing and results](pages/Testing-and-Results.md)
- [STEM learning activities](pages/STEM-Learning-Activities.md)
- [Forks and experiments](pages/Forks-and-Experiments.md)
- [Troubleshooting](pages/Troubleshooting.md)
- [Repository links](pages/Repository-Links.md)
- Navigation: `_Sidebar.md` and `_Footer.md`.

The `[[Page-Name]]` notation inside these pages is GitHub Wiki navigation. It is intentional: these links target Wiki pages after publication. For local reading, use the file links above. Repository-specific URLs are collected on `Repository-Links.md` so they can be filled in once the real remote exists.

## Publish for the first time

1. Enable the repository Wiki in GitHub settings if necessary, then create and save an initial `Home` page in the Wiki tab. This initializes the Wiki repository.
2. Open a terminal at the main repository root. Replace `YOUR-USERNAME` and the repository name below, then clone the Wiki:

   ```powershell
   git clone https://github.com/YOUR-USERNAME/drone-for-edu.wiki.git wiki-checkout
   ```

3. For a newly initialized Wiki, copy the supplied pages:

   ```powershell
   Copy-Item -Path .\wiki\pages\*.md -Destination .\wiki-checkout\
   ```

   This replaces any same-named page, including the initial `Home.md`. If the Wiki already contains real content, merge the desired changes instead of blindly copying templates over it. Copy only `pages/*.md`, not this publishing README.

4. Edit `wiki-checkout/Repository-Links.md` to add the actual repository URLs. Review all pages and confirm that the remaining template fields are intentional.
5. Review and publish:

   ```powershell
   git -C wiki-checkout status
   git -C wiki-checkout diff
   git -C wiki-checkout add .
   git -C wiki-checkout commit -m "Add Drone for Edu Wiki pages"
   git -C wiki-checkout push
   ```

The clone follows the Wiki's own default branch; do not assume it is named `main`. The main repository ignores `wiki-checkout/` so this separate Git repository is not accidentally committed inside it.

## Keeping pages in sync

Use `wiki/pages/` as the reviewed source for future page updates. Before publishing an update, pull the Wiki checkout and reconcile any edits made through GitHub. Commit changes to the main repository, then copy only the intended pages into the Wiki checkout, review the diff, and push its default branch. No automatic synchronization is configured.

GitHub's [official Wiki editing guide](https://docs.github.com/en/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages) explains the separate Wiki Git repository and page filenames. These publication instructions were checked on 2026-09-06.
