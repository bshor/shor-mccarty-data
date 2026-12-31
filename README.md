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

Earlier releases are on the [Harvard Dataverse](https://americanlegislatures.com/data/).

## Citation

Please cite the data and the papers:

Shor, Boris, and Nolan McCarty. 2011. "The Ideological Mapping of American Legislatures." *American Political Science Review* 105(3): 530–551. [doi:10.1017/S0003055411000153](https://doi.org/10.1017/S0003055411000153)

Shor, Boris, and Nolan McCarty. 2022. "Two Decades of Polarization in American State Legislatures." *Journal of Political Institutions and Political Economy* 3(3–4): 343–370. [doi:10.1561/113.00000063](https://doi.org/10.1561/113.00000063)

## License

[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)
