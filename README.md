# Shor-McCarty State Legislature Ideology Data

Common-space ideology scores for U.S. state legislators and legislative chambers, by Boris Shor and Nolan McCarty. Scores are comparable across states and over time. The project site is [americanlegislatures.com](https://americanlegislatures.com/data/).

**December 2026 release:** 1993–2024, 29,053 state legislators and 2,928 chamber-years. Download the files from the [Releases page](https://github.com/bshor/shor-mccarty-data/releases/tag/december-2026).

| File | Contents |
|---|---|
| `shor-mccarty-1993-2024-individual-december-2026` (`.rds`, `.dta`, `.csv`) | One ideology score per legislator, with years served and districts |
| `shor-mccarty-1993-2024-aggregate-december-2026` (`.rds`, `.dta`, `.csv`) | Chamber and party medians, polarization and related measures by state and year |
| `codebook-individual-december-2026.pdf`, `codebook-aggregate-december-2026.pdf` | Codebooks |
| `shor-mccarty-1993-2024-december-2026.zip` | All six data files (R, Stata and CSV) |

In R, load the `.rds` files with `readRDS()`; no packages are needed.

## Earlier releases

Copies of earlier releases are here, and the originals are on the [Harvard Dataverse](https://dataverse.harvard.edu/dataverse/bshor):

- [January 2025](https://github.com/bshor/shor-mccarty-data/releases/tag/january-2025) (1993–2022)
- [April 2023](https://github.com/bshor/shor-mccarty-data/releases/tag/april-2023) (1993–2020)
- [July 2020](https://github.com/bshor/shor-mccarty-data/releases/tag/july-2020) (1993–2018)
- [May 2018](https://github.com/bshor/shor-mccarty-data/releases/tag/may-2018) (1993–2016)
- [June 2015](https://github.com/bshor/shor-mccarty-data/releases/tag/june-2015) (1993–2014)
- [July 2014](https://github.com/bshor/shor-mccarty-data/releases/tag/july-2014) (1993–2013)
- [May 2013](https://github.com/bshor/shor-mccarty-data/releases/tag/may-2013) (1993–2011)

The first release, from 2012, is the [replication data](https://doi.org/10.7910/DVN/RCMM6E) for the 2011 paper.

## Citation

Please cite the data and the papers:

Shor, Boris, and Nolan McCarty. 2011. "The Ideological Mapping of American Legislatures." *American Political Science Review* 105(3): 530–551. [doi:10.1017/S0003055411000153](https://doi.org/10.1017/S0003055411000153)

Shor, Boris, and Nolan McCarty. 2022. "Two Decades of Polarization in American State Legislatures." *Journal of Political Institutions and Political Economy* 3(3–4): 343–370. [doi:10.1561/113.00000063](https://doi.org/10.1561/113.00000063)

## License

[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) for the January 2025 and December 2026 releases. Releases before 2025 are [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/), as on Dataverse.
