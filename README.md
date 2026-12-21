# Reposito

**English** | [Deutsch](README.de.md)

Git in [Total Commander](https://www.ghisler.com) (file system plugin), 32 and 64 bit.
Reposito shows your Git repositories as a file system: the working copy with a status column, branches, the commit log, and commit, pull, push, fetch and clone – right in the panel, with Total Commander's own keys. It uses the installed `git.exe`, so it works with every Git service (GitHub, GitLab, Bitbucket, Gitea, your own server) and with local repositories. Native, no runtime, nothing to install besides the plugin and Git.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshot-dark.png">
  <img src="docs/screenshot-light.png" alt="Reposito in Total Commander: the working copy of a repository with the Git status of each file on the left, the commit log on the right">
</picture>

## Layout

Open *Reposito* from Network Neighborhood / the file system list.

- The main folder lists your repositories plus **(Add repository)**, **(Clone)** and **(Settings)**. A repository can be removed from the list; its files are kept.
- A repository folder holds **Working copy**, **Branches**, **Log** and the actions **(Commit all)**, **(Commit staged)**, **(Fetch)**, **(Pull)** and **(Push)**.
- **Working copy** shows the real files of the repository with their Git status (modified, staged, new, deleted) as an icon and in the columns. Normal file operations work as usual.
- **Branches:** Enter checks a branch out, F7 creates a new branch, Del deletes it; rename and merge into the current branch are in the context menu.
- **Log:** one entry per commit with hash, subject, date and author. F3 / F5 shows the commit (`git show`); the context menu checks the commit out, reverts it or copies its hash.

## Actions

The context menu (Alt+Enter, or right click) offers, depending on what is selected:

- Stage / unstage files and folders, show the changes (diff), discard changes, add to `.gitignore`.
- Commit all, commit staged, or commit only the selected file or folder; the message is asked for in a small window.
- File and folder history, the last change, blame (line by line). Diff, history and blame open in Lister, or in the default text editor if you prefer (setting).
- Pull, push and fetch with a progress window and a Cancel button; friendly messages when a repository has no remote yet or a branch is not linked to a remote branch.
- Clone a repository by URL into a folder of your choice; it is added to the list.
- Show in Explorer, copy the commit hash.

Light and dark design in the Windows 11 look (the settings window follows the Windows light / dark setting and accent color), English and German user interface plus eight more languages.

## Download and installation

1. Download **`Reposito.zip`** from the [latest release](https://github.com/naderi/tc-reposito/releases/latest).
2. Open the ZIP in Total Commander (Enter on the file) and confirm the question whether to install the plugin.

Requires Total Commander 32 or 64 bit on Windows 10 or 11, and [Git for Windows](https://git-scm.com/download/win). If `git.exe` is not found on the path, set it in `Reposito.ini`.

### Updating

Total Commander keeps a file system plugin loaded until it exits, so `Reposito.wfx` / `Reposito.wfx64` cannot be overwritten while Total Commander is running. Close Total Commander and install the new version, or rename the loaded file (for example to `Reposito.wfx64.old`), copy the new one next to it and restart Total Commander.

## Settings

Right-click *Reposito* in Network Neighborhood and choose *Properties…* (or press Alt+Enter on `..` in the main folder). The window offers:

- open diff, history and blame in the default text editor,
- show the Reposito menu on right click.

`Reposito.ini` (in the plugin's folder; if that is read-only, next to `wincmd.ini`) holds the settings and your repository list:

| Section / key | Values | Meaning |
|---|---|---|
| `[Repos]` | `Name=C:\path\to\repo` | The repositories shown in the main folder |
| `[Settings]` `Git` | path of `git.exe` | Only needed if Git is not found automatically; may use `%COMMANDER_PATH%` or be relative to the Total Commander folder |
| `[Settings]` `OpenAsText` | `1` / `0` (default `0`) | Open diff, history and blame in the default text editor instead of Lister |
| `[Settings]` `TextEditor` | path of a program | Editor for those files instead of the program that handles `.txt` |
| `[Settings]` `RightClickMenu` | `1` / `0` (default `1`) | Show the Reposito menu on right click in a Reposito panel |

## Portable use

Reposito is portable together with a portable Total Commander: `Reposito.ini` lives in the plugin's folder, so the settings and your repository list travel with it (an earlier one next to `wincmd.ini` is taken over on the first start). The only thing outside is `git.exe`: put [PortableGit or MinGit](https://git-scm.com/download/win) somewhere (for example next to Total Commander) and point `Git` to it. The path may start with `%COMMANDER_PATH%` (Total Commander's own folder) or be relative to that folder, so it keeps working when the drive letter changes:

```ini
[Settings]
Git=%COMMANDER_PATH%\..\PortableGit\cmd\git.exe
```

Any other environment variable works as well. Without a `Git` entry, Reposito looks on the `PATH` and then in the usual Git for Windows folders. Repositories in `[Repos]` are stored as absolute paths.

## Languages

Reposito speaks English, German, Spanish, French, Russian, Ukrainian, Chinese (Simplified), Hindi, Portuguese and Persian. It follows the Windows display language; to pick another one, set `Language=<name or code>` in the `[Reposito]` section of `Reposito.ini` (for example `Persian` or `fa`; `auto` follows Windows, `tc` follows Total Commander's own language).

The texts are plain `.lng` files in the `Languages` folder. To add a language, copy `Languages\Template.lng`, translate the right-hand sides and save it under a new name – it appears in the language list.

Corrections and new translations from native speakers are very welcome – please send them as an [issue](https://github.com/naderi/tc-reposito/issues) on this repository.

## License

Freeware – free to use, but **not for sale**. See [LICENSE](LICENSE).

## Support

If Reposito saves you time, you can support its development on Ko‑fi. ☕

<a href='https://ko-fi.com/N7N123QIX0' target='_blank'><img height='36' style='border:0px;height:36px;' src='https://storage.ko-fi.com/cdn/kofi2.png?v=6' border='0' alt='Buy Me a Coffee at ko-fi.com' /></a>

---

© 2026 [Ali Naderi](https://github.com/naderi) · [digitalent.dev](https://digitalent.dev/en/)
