# VC-3-Value-Conflict-Contagion-and-Governance-in-Push-and-Pull-Supply-Chains

The code reproduces **Figures 4–12** of the manuscript. It combines a three-party evolutionary game (value-conflicted node, downstream responder, consumer) with an extended SIR contagion model containing isolation (`L`) and preventive internalisation (`V`) states.

---

## Repository structure

    .
    ├── README.md
    ├── LICENSE
    ├── scripts/      # R scripts for Figures 4–12
    ├── figures/      # Exported figures (PDF / TIFF / PNG)
    └── tables/       # Simulation metrics (e.g., Push_Pull_Metrics.csv)

---

## Scripts and figures

| Figure | Script | Content |
|---|---|---|
| **Fig. 4** | `code_for_fig4.R` | Time evolution of game strategies `x, y, z` converging to `E_8=(1,1,1)` |
| **Fig. 5** | `code_for_fig5.R` | 3D phase portrait from 500 random initial conditions |
| **Fig. 6** | `code_for_fig6.R` | Baseline contagion dynamics under no intervention |
| **Fig. 7** | `code_for_fig7.R` | 2×2 governance comparison (S1–S4) with S3/S4 inset |
| **Fig. 8** | `code_for_fig8.R` | One-at-a-time sensitivity of `I_max` and `R_end` (panels a–e) |
| **Fig. 9** | `code_for_fig9.R` | Two-parameter heatmaps of `I_max` (panels a–b) |
| **Fig. 10** | `code_for_fig10.R` | Multi-round game–contagion coupling dynamics |
| **Fig. 11** | `code_for_fig11.R` | Push vs. pull comparison: `I(t)` and stacked state composition |
| **Fig. 12** | `code_for_fig12.R` | `(β, ε)` phase map and pull `I_max–L_max` trade-off |

Figure numbers follow the manuscript; scripts and file names use the same working order.

---

## Requirements and usage

- R ≥ 4.3.1
- Packages: `deSolve`, `ggplot2`, `dplyr`, `tidyr`, `patchwork`, `plotly`, `grid`, `magick`, `kaleido`

Install packages:

    install.packages(c(
      "deSolve", "ggplot2", "dplyr", "tidyr",
      "patchwork", "plotly", "grid", "magick", "kaleido"
    ))

Run a script directly:

    source("scripts/code_for_fig7.R")

Or run all scripts:

    scripts <- list.files("scripts", pattern = "\\.R$", full.names = TRUE)
    for (s in scripts) source(s)

Outputs are written to `figures/` and `tables/`.

---

## Notes

- `L` denotes the isolation pool; `Q` is reserved for quarterly order volume.
- `gamma_c` denotes the conflict resolution rate.
- Small end-of-horizon infection values (e.g., `I_end ≈ 0.41%`) are finite-time numerical residuals, not endemic steady states.
- When `P > 0`, `R_end` includes both infection-induced recovery and preventive internalisation.
- Fig. 5 uses `set.seed(123)` for the 500 random initial conditions.
- 2D figures are saved as 600 dpi TIFF + PDF; the 3D figure is exported via `plotly::save_image()`.

---

## License

MIT License. See `LICENSE`.
