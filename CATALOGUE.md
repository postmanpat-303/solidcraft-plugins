# Working with the plugin sources

[Back to the catalogue](README.md)

Each plugin folder contains its guide, release inventory and a Git submodule named `source`. The submodule points to the project’s own history. This keeps update addresses and older release links working.

| Folder | Source | Current download |
| --- | --- | --- |
| `plugins/windcraft` | [WindCraft](https://github.com/postmanpat-303/windcraft-plugin/tree/e039e58d5167d007fa0cdd2f7b23475b089af8e0) | [v2.4.2](https://github.com/postmanpat-303/windcraft-plugin/releases/tag/v2.4.2) |
| `plugins/sign-maker` | [Sign Maker](https://github.com/postmanpat-303/SignMaker-for-SolidCraft/tree/8a51dc1dbc253e3dc8c592b47b83237326783399) | [v0.5.14](https://github.com/postmanpat-303/SignMaker-for-SolidCraft/releases/tag/v0.5.14) |

## Clone the catalogue and both sources

    git clone --recurse-submodules https://github.com/postmanpat-303/solidcraft-plugins.git
    cd solidcraft-plugins
    git submodule status

In an existing clone, run `git submodule update --init --recursive`. GitHub’s **Download ZIP** for this catalogue omits the contents of the submodules. For a single project, use its own repository or the source downloads on its release page.

## Check a download

Find the plugin’s `sha256` in [catalog.json](catalog.json) or compare the downloaded archive against the checksums attached to its official release.

On Windows, with PowerShell in your download directory, run the command for your ZIP.

    Get-FileHash -Algorithm SHA256 .\windcraft-2.4.2.zip
    Get-FileHash -Algorithm SHA256 .\sign-maker-0.5.14.zip

## Maintain the collection

1. Publish each plugin in its own repository. Keep its plugin ID and update location stable.
2. Update the submodule to the reviewed commit. Record the version, source commit, minimum SolidCraft version, permissions, package URL and SHA-256 digest in [catalog.json](catalog.json).
3. Refresh the project page and its `releases.md` and `releases.json` inventories. Include links to the original downloads. Distinguish standalone software, optional packages and plugin installers.
4. Check the homepage links, compare release checksums and verify the source pins in a fresh recursive clone. Update the Workshop link after the listing is public.

The catalogue and both projects use the MIT licence. See each source repository for third-party notices and terms that apply to bundled dependencies.
