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

## Original executable downloads

Original executable and documentation packages: <https://vc.vvv.kyiv.ua/download/>

The [4.05 release](https://github.com/aint-no-code/vc/releases/tag/v4.05)
includes the unchanged [vc405sw.zip](https://vc.vvv.kyiv.ua/download/vc405sw.zip)
shareware distribution with `VC.COM`, `VCSETUP.COM`, help and documentation.
It is an original upstream executable package, not a build made by this mirror.
Its bundled files are dated 16 June 2000; the server lists this ZIP as last
modified on 21 February 2001. These dates differ from the source archive date.

The upstream download index lists alpha executable packages through 4.99.08,
but no matching 4.99.09 executable. The 4.99.09 alpha release therefore provides
sources only, without an older executable attached under the newer version.
Executable packages are release assets and are not committed to Git.

## Preservation

Source filenames, letter case, file contents, encodings, and DOS line endings
are preserved exactly as distributed. Original source ZIP files remain available
from the upstream links above. GitHub also generates source ZIP and tar.gz
downloads for each release. Git does not preserve file modification times in a
checkout; the original upstream archives preserve those timestamps.

The import commits and annotated tags use each archive's HTTP `Last-Modified`
timestamp, shown above in UTC. These are archive publication timestamps, not
recovered development commit dates. The download index displays the same times
in Kyiv local time. Import author and committer metadata use
`vc <hostmaster@vvv.kyiv.ua>` as requested by the mirror maintainer; these commits
were created for this mirror and are not original upstream Git commits.
The repository's pre-existing setup commit is retained unchanged.

The tag dates and GitHub release `created_at` values retain the historical source
archive timestamps. GitHub's displayed publication date (`published_at`) records
publication of this mirror release and cannot be backdated through the supported
[release API](https://docs.github.com/en/rest/releases/releases#update-a-release).
Historical dates are also stated in each release's notes. Later mirror
documentation commits use their actual edit dates.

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

Original executable archive SHA-256:

```text
3c43b8b12d9b986d4f09c70179d845694bda5872ebc2531357ed07ca5bd0ed6b  vc405sw.zip
```
