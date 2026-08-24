# us-settlement-age

Two centuries of American settlement, animated from a single raster.

![Final frame](settlement.mp4)

HISDAC-US records, for every 250 m cell of the conterminous United States, the
year its first structure appears in the property record. The dataset is
*cumulative* — a cell becomes built and stays built — so the entire 1810–2020
animation comes from one layer and a moving threshold, rather than from 43
separate rasters.

Three terra verbs do the whole job:

| verb | what it does here |
|---|---|
| `clamp()` | sends values outside 1810–2020 to `NA` |
| `aggregate(fun = "min")` | 250 m → 2.5 km, keeping the *earliest* year in each block |
| `ifel()` | vectorised if-else on the raster: each frame is the layer masked to cells built at or before year *y* |

## Reproducing

Download the **Historical settlement year built layer for the U.S. 1810–2020,
Version II** from the HISDAC-US dataverse
([doi:10.7910/DVN/HHFM5E](https://doi.org/10.7910/DVN/HHFM5E)) and unpack it to
`dataverse-files/v2/`, so that `dataverse-files/v2/FBUY.tif` exists. The source
data is not committed here — it is ~350 MB and available from the DOI.

```r
install.packages(c("terra", "here", "sf", "rnaturalearth", "av"))
quarto::quarto_render("us-settlement-age.qmd")
```

Outputs `index.html` (self-contained report) and `settlement.mp4`
(1200 × 860, 241 frames at 15 fps, ~16 seconds).

`params$agg_factor` controls resolution: 10 gives 2.5 km cells and renders in
under a minute; 5 gives 1.25 km and takes roughly four times as long.

## Two things worth knowing about the data

**Colour is a date, not a density.** The ramp runs from the year a cell was
first built, 1810 at the dark end to 2020 at the light end. It is not intensity
of development.

**Absence means "no record", not always "no buildings".** Dates come from
property assessment archives, and coverage varies by jurisdiction. In Version I
of this dataset, 20.8% of built-up cells carried no build year at all, and the
gaps followed state lines rather than settlement history — Vermont was 99.9%
undated, Wisconsin 91.8%, against 2.4% in Tennessee. Version II adds Parcel
Atlas and BuildZero alongside ZTRAX to fill those gaps, and moves undated cells
into a separate `NobuiltYear.tif` layer rather than encoding them as a sentinel
value inside the raster. Straight-edged voids in the animation are worth
treating as missing records until shown otherwise.

## Credit

Ahn, Y., Leyk, S., Uhl, J. H. & McShane, C. M. (2023). *Gridded Settlement Data
for the Conterminous United States Over 200 Years*. Harvard Dataverse.
[doi:10.7910/DVN/HHFM5E](https://doi.org/10.7910/DVN/HHFM5E) — CC BY 4.0.
Derived from Zillow ZTRAX, Parcel Atlas and BuildZero Open City Model.

Described in Ahn et al. (2024), *An Integrated Multi-Source Dataset for
Measuring Settlement Evolution in the United States from 1810 to 2020*,
Scientific Data, [doi:10.1038/s41597-024-03081-x](https://doi.org/10.1038/s41597-024-03081-x).
