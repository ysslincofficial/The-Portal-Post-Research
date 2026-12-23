# Supply Chain and Regional Economic Reports

This repository contains R Markdown analyses and rendered HTML reports by Caleb Clarke / Your Sweet Spot Life (YSS).

## Reports

| Report | R Markdown source | Rendered HTML |
| --- | --- | --- |
| Canadian Supply Chain Overview | [`Canada Supply Chain Overview.Rmd`](Canada%20Supply%20Chain%20Overview.Rmd) | [`Canada-Supply-Chain-Overview.html`](Canada-Supply-Chain-Overview.html) |
| Ocean Falls Development Report (2024) | [`Ocean Falls economic development report.Rmd`](Ocean%20Falls%20economic%20development%20report.Rmd) | [`YSS Ocean Falls Development Report (2024).html`](YSS%20Ocean%20Falls%20Development%20Report%20%282024%29.html) |

## Canadian Supply Chain Overview

Examines the effects of COVID-19 and geopolitical disruptions on Canadian supply chains, including:

- Consumer Price Index trends
- Interprovincial and international trade flows
- Transportation and industrial activity
- Small and medium-sized enterprise statistics
- Trade forecasting and supply-chain indicators

The report uses Statistics Canada data through `statcanR` and economic data through `rdbnomics`.

## Ocean Falls Development Report

Explores the economic history and redevelopment context of Ocean Falls, British Columbia, covering:

- Local history and population decline
- Climate and geographic characteristics
- Renewable energy and hydropower
- Economic opportunities for the community

The source report includes interactive visualizations powered by Shiny and Plotly.

## Viewing the Reports

Open the HTML files directly in a web browser. The rendered reports include the final tables, charts, and interactive elements.

## Rebuilding from Source

### Prerequisites

- R 4.x
- RStudio or the R Markdown toolchain

Install the packages used across the reports:

```r
install.packages(c(
  "tidyverse", "tidytext", "lubridate", "scales", "rdbnomics",
  "bookdown", "RColorBrewer", "viridis", "treemap", "forecast",
  "networkD3", "pander", "ggplot2", "dplyr", "tidyr", "ggthemes",
  "shiny", "plotly", "statcanR"
))
```

Render either report from R:

```r
rmarkdown::render("Canada Supply Chain Overview.Rmd")
rmarkdown::render("Ocean Falls economic development report.Rmd")
```

## Data and Reproducibility

Some report data is retrieved dynamically from Statistics Canada and DBnomics. Network availability and upstream data revisions may affect rendered results. Inline code and narrative in the `.Rmd` sources document the calculations and data transformations.

## Repository Files

- `.Rmd` files: editable analysis sources
- `.html` files: self-contained rendered reports

## Author

Caleb Clarke — Your Sweet Spot Life (YSS)

## License and source terms

No repository-wide license has been declared for these reports. Do not assume that the analysis, text, or rendered reports may be reused or redistributed without permission from their rights holders. External datasets, packages, and other referenced material remain subject to their own terms. The MIT licenses for S.T.A.R.Tbox and Hydro Lodge do not apply to this repository.