# Quake2XP Preservation Mirror

This repository is a Git mirror of the original Quake2XP SourceForge SVN
project, preserved for historical reference.

Quake2XP is a Quake II graphics port/source port that updates the original
Quake II experience with a modern OpenGL renderer, per-pixel lighting,
shadows, shader effects, OpenAL audio, high resolution lightmaps, expanded
media support, and other engine work developed over many years.

## Origin

- Original project: <https://sourceforge.net/projects/quake2xp/>
- SourceForge SVN root: <https://svn.code.sf.net/p/quake2xp/code>
- SourceForge SVN trunk: <https://svn.code.sf.net/p/quake2xp/code/trunk>
- SourceForge code browser: <https://sourceforge.net/p/quake2xp/code/HEAD/tree/>
- Current public project page: <https://www.moddb.com/mods/quake-2-xp>

The local Git history was produced from the SourceForge SVN repository. The
latest mirrored SVN revision in this repository is `r1542`, committed on
`2025-07-04`, and the mirror state was recorded here as of `2026-05-16`.

The original SVN tree layout has been preserved. The main engine source is
under `trunk/`; other top-level directories such as `glsl/`, `maps/`, `mapsr/`,
`mapsx/`, and `tools/` reflect the upstream SourceForge repository layout.

## Original Author

Quake2XP was primarily authored by Kirill, known in the Quake community as
`Barnes` and earlier as `Kirk Barnes`. SourceForge lists the project as
"Brought to you by" `kirkbarnes` and `krigssvin`; ModDB identifies
`KirkBarnes` as creator and lists the developer as `Quake2xp Team`.

Quake Gate published a memorial article on `2026-01-31` reporting that Kirill,
known as Barnes/Kirk Barnes, had passed away. The article describes him as the
author of the Quake 2 XP port, developed over roughly 20 years, and links to a
2012 interview with him.

This mirror is maintained in respect of that work and to keep the project
available to the Quake and source port communities.

## Repository Status

- Preservation mirror, not the original upstream project.
- Mirrored from SourceForge SVN history.
- Latest mirrored SVN revision: `r1542`.
- Latest mirrored commit date: `2025-07-04`.
- Mirror recorded as of: `2026-05-16`.
- Git branch in this mirror: `master`.

## Runtime Assets And Releases

This Git mirror preserves the source tree and related source-controlled data,
but it is not by itself a complete playable Quake2XP installation. The engine
is tightly coupled to external game data, Quake2XP media archives, shaders, and
map relight data.

As checked on `2026-05-16`, ModDB lists the latest public release set as:

| Role | ModDB entry | Archive | Date | Size | MD5 |
| --- | --- | --- | --- | --- | --- |
| Latest full package | [quake2xp 1.27 beta2](https://www.moddb.com/mods/quake-2-xp/downloads/quake2xp127-beta2) | `q2xp127beta2x64.7z` | `2024-10-09` | `1.11gb` | `4d329a047b50497de94ddebc70fd79df` |
| Latest patch | [quake2xp 127 beta3](https://www.moddb.com/mods/quake-2-xp/downloads/quake2xp-beta3) | `q2xp127beta3.7z` | `2024-12-31` | `8.82mb` | `184db0bd4cdcf4a94a8f15b656520a49` |

The `1.27 beta2` package is described as a native x64 release with OpenGL
4.5/4.6 core profile support, precompressed DDS textures, compute-shader blur,
HDR monitor support, and other renderer/media changes. The `127 beta3` patch is
described as fixing AMD-card issues and adding shadow maps instead of shadow
volumes.

Important asset groups:

- Original Quake II data: `baseq2/pak0.pak` from a legitimate Quake II
  installation, plus the official 3.20 update data that provides
  `baseq2/pak1.pak` and `baseq2/pak2.pak`.
- Official mission-pack data: `xatrix/` for The Reckoning and `rogue/` for
  Ground Zero require their original `pak*.pak` and `video/` assets. This repo
  includes source directories such as `trunk/xsrc/` and `trunk/roguesrc/`, but
  not the commercial mission-pack assets.
- Quake2XP media packages: the runtime expects Quake2XP `.pkx` media in the
  game data directories (`baseq2/`, and where applicable `xatrix/` and
  `rogue/`). `trunk/Readme_Linux.txt` points to a Yandex Disk location for
  those media packages; the current public release archives are listed on
  ModDB.
- Shaders: the source-controlled `glsl/` directory contains the renderer shader
  programs and include files. The Linux notes say this folder must be copied
  under `baseq2/glsl/`; the Visual Studio project also references shader files
  through `../baseq2/glsl/...`.
- Relight data: `maps/`, `mapsr/`, and `mapsx/` contain `.xplit` files tied to
  Quake II, Ground Zero/Rogue, and The Reckoning/Xatrix map names. The Linux
  notes explicitly call out `maps/` for vanilla Quake II and `mapsx/` for
  Xatrix.
- Optional music: the engine can play OGG/WAV music from paths such as
  `baseq2/music/trackXX.ogg` or other OGG/WAV files under `baseq2/music/`.
- Companion tools: the SourceForge Files area currently exposes a `tools/`
  folder with utilities/scripts such as `qrad3.exe`, `q3-md3.ms`,
  `q3-md3_withNormals.ms`, `md2tagExport.ms`, and `importmd2.ms`. These are
  related tooling, not the latest runtime/media release.

For archival clarity, this mirror should not import commercial Quake II data or
third-party media archives unless their redistribution terms are independently
verified.

## Licensing

SourceForge lists Quake2XP as `GNU General Public License version 2.0 (GPLv2)`.
Many source files also carry GPL notices from id Software and/or Quake2xp Team.
Some bundled third-party files carry their own notices. Treat the notices in the
individual files and directories as authoritative.

Quake II game data, mission pack data, textures, audio, and other proprietary
assets are not provided by this mirror and remain subject to their original
owners' licenses.

## Archival Snapshots

The following pages were saved or checked in the Internet Archive as part of
this preservation work. Fresh captures were created with Save Page Now on
`2026-05-16` unless otherwise noted.

| Page | Live URL | Wayback URL |
| --- | --- | --- |
| SourceForge project summary | <https://sourceforge.net/projects/quake2xp/> | <https://web.archive.org/web/20260516141114/https://sourceforge.net/projects/quake2xp/> |
| SourceForge SVN code browser | <https://sourceforge.net/p/quake2xp/code/HEAD/tree/> | <https://web.archive.org/web/20260516141109/https://sourceforge.net/p/quake2xp/code/HEAD/tree/> |
| SourceForge files page | <https://sourceforge.net/projects/quake2xp/files/> | <https://web.archive.org/web/20260516141347/https://sourceforge.net/projects/quake2xp/files/> |
| SourceForge `kirkbarnes` profile | <https://sourceforge.net/u/kirkbarnes/profile/> | <https://web.archive.org/web/20260516141348/https://sourceforge.net/u/kirkbarnes/profile/> |
| ModDB project page | <https://www.moddb.com/mods/quake-2-xp/> | <https://web.archive.org/web/20260516141254/https://www.moddb.com/mods/quake-2-xp/> |
| ModDB downloads page | <https://www.moddb.com/mods/quake-2-xp/downloads> | <https://web.archive.org/web/20250425142051/https://www.moddb.com/mods/quake-2-xp/downloads> |
| Quake Gate Barnes memorial | <https://quakegate.ru/news/1308/> | <https://web.archive.org/web/20260516141021/https://quakegate.ru/news/1308/> |
| Quake Gate Barnes interview | <https://quakegate.ru/textz/articlez/barnes-interview/> | <https://web.archive.org/web/20260516141113/https://quakegate.ru/textz/articlez/barnes-interview/> |
| Quake Gate Quake2XP FAQ | <https://quakegate.ru/forum/topic726/> | <https://web.archive.org/web/20260516141310/https://quakegate.ru/forum/topic726/> |
| Quake Gate Linux build notes | <https://quakegate.ru/textz/help/how-to-quake2xp-on-linux/> | <https://web.archive.org/web/20260516141255/https://quakegate.ru/textz/help/how-to-quake2xp-on-linux/> |

The ModDB downloads page and individual ModDB file pages did not accept fresh
Save Page Now captures during this pass, returning archive-side `520`
responses. The table therefore links to the closest available successful
Wayback capture found for the downloads page; no existing Wayback captures were
found for the individual `1.27 beta2` and `127 beta3` file pages.

## Notes For Future Maintainers

- Preserve the SVN-origin history and directory layout where possible.
- Avoid rewriting history unless there is a clear archival reason.
- Keep provenance notes and archived references up to date if public pages move
  or disappear.
- Prefer additive documentation over source changes unless future maintainers
  deliberately choose otherwise.
