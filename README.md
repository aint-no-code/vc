# Volkov Commander source mirror

This is an **unofficial mirror** of the original Volkov Commander sources by
Vsevolod V. Volkov. It is maintained for preservation and convenient access
through Git. It is not an official project or an actively maintained fork.

Original website: <https://vc.vvv.kyiv.ua/>

Original source files and download index: <https://vc.vvv.kyiv.ua/download/src/>

## Versions

Each tagged version contains the complete source snapshot from its archive at
the repository root. Older files absent from the next archive are removed when
importing that version. Use a tag to browse or check out an earlier version.

| Version | Git tag | Original archive | Archive Last-Modified |
| --- | --- | --- | --- |
| 4.05 | `v4.05` | [vc405.zip](https://vc.vvv.kyiv.ua/download/src/vc405.zip) | 2000-06-22 18:48:34 UTC |
| 4.99.09 alpha | `v4.99.09-alpha` | [vc49909.zip](https://vc.vvv.kyiv.ua/download/src/vc49909.zip) | 2002-11-23 15:26:40 UTC |

## Preservation

Source filenames, letter case, file contents, encodings, and DOS line endings
are preserved exactly as distributed. The original ZIP files are also attached
to the corresponding GitHub releases; they preserve the original file timestamps.
Git does not preserve file modification times in a checkout.

The import commits and annotated tags use each archive's HTTP `Last-Modified`
timestamp, shown above in UTC. These are archive publication timestamps, not
recovered development commit dates. The download index displays the same times
in Kyiv local time. Import author and committer metadata use
`vc <hostmaster@vvv.kyiv.ua>` as requested by the mirror maintainer; these commits
were created for this mirror and are not original upstream Git commits.
The repository's pre-existing setup commit is retained unchanged.

No source changes, encoding conversions, or modern build patches are included.
The supplied `MAKE.BAT` scripts reference historical DOS assembler and linker
tools. No successful build is claimed by this mirror.

## License

The original sources are copyright 1991-2000 Vsevolod V. Volkov.
See [LICENSE.TXT](LICENSE.TXT) for the original license, reproduced unchanged.

## Archive checksums

SHA-256 checksums of the downloaded original ZIP files:

```text
c4ede94b833ea81da24483231de157bd64b67cf1ec66a77be383490046889c3e  vc405.zip
b70fda9f9c94a321681dc49828f99ff4abe2c2f741e85c5bffab7ab6310b9f93  vc49909.zip
```
