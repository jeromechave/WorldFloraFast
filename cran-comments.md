## Submission

This is a new submission.

WorldFloraFast is a faster, refactored derivative of the 'WorldFlora' package
(CRAN; Kindt 2020, doi:10.1002/aps3.11388). Roeland Kindt, the author of
'WorldFlora', is listed as author and copyright holder.

## R CMD check results

0 errors | 0 warnings | 1 note

* New submission.
* Possibly misspelled words in DESCRIPTION: Kindt (author name), WFO (World Flora
  Online, spelled out in the Description), WorldFlora (package name), Zenodo (the
  data repository from which the backbone is downloaded). These are correct.

## Examples in \dontrun{}

The examples of WFO.download(), WFO.releases(), WFO.remember(), WFO.browse() and
the last example of WFO.match() need the complete World Flora Online backbone,
a download of about 1 GB from Zenodo, and are therefore wrapped in \dontrun{}.
All other examples run on the small backbone extracts shipped in data/.

## Internet resources and files written

* Downloads use tryCatch() and fail with an informative error when Zenodo cannot be
  reached; tests and vignette do not use the internet (the tests point the Zenodo
  address to an invalid host and pass without network access).
* The backbone is stored in tools::R_user_dir("WorldFloraFast", "data") only when
  the user calls WFO.download(). Old releases can be listed and deleted with
  WFO.releases(remove = ...). Tests redirect the user directories to tempdir().

## Test environments

* local: Ubuntu 24.04, R 4.3.3
* win-builder: R-devel (2026-12-12 r91071) and R-release (4.6.2)

The macOS builder returned "502 Bad Gateway" and could not be used; the package
has no compiled code.

On win-builder R-release, the URL check of the Zenodo record of the backbone
timed out. The help page now gives the record by its DOI
(10.5281/zenodo.18007552), which resolves to the same Zenodo record.
