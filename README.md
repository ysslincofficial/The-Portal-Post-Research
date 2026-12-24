# Supply Chain and Regional Economic Reports

This repository contains two R Markdown analyses and their rendered HTML reports by Caleb Clarke for Your Sweet Spot Life (YSS), contributing supply-chain and regional economic research to The Portal Post. It contains research reports, not a deployed data service.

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

The report downloads Statistics Canada tables using the `statcanR` client, including tables 18-10-0006-01, 12-10-0088-01, and 18-10-0266-01.

## Ocean Falls Development Report

Explores the economic history and redevelopment context of Ocean Falls, British Columbia, covering:

- Local history and population decline
- Climate and geographic characteristics
- Renewable energy and hydropower
- Economic opportunities for the community

The report cites sources including Climate & Weather Canada, Boralex, BC Ferries, CBC, BC Hydro, and Wikipedia. Source citations identify where factual information was obtained; verify source-specific terms before reusing any separately reproduced material.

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

The `statcanR` package is MIT-licensed. Its documentation states that Statistics Canada data is provided under the Statistics Canada Open Licence; retain the required source attribution when using that data. The `rdbnomics` R package is AGPL-3 licensed and is listed in the report setup, but no DBnomics data calls were found in the report source. These are external software packages, not bundled copies of their source code; each package remains under its own license.

Render either report from R:

```r
rmarkdown::render("Canada Supply Chain Overview.Rmd")
rmarkdown::render("Ocean Falls economic development report.Rmd")
```

## Data and Reproducibility

Some report data is retrieved dynamically from Statistics Canada. Network availability and upstream data revisions may affect rendered results. Inline code and narrative in the `.Rmd` sources document the calculations and data transformations. Preserve Statistics Canada source attribution and check the terms for any other data or material you reuse.

## Repository Files

- `.Rmd` files: editable analysis sources
- `.html` files: rendered reports

## Author

Analysis by Caleb Clarke — Your Sweet Spot Life (YSS)

## What support enables

Support helps maintain and extend the two documented research reports through data analysis, report updates, and further investigation of Canadian supply chains and regional economic development. Data availability and upstream revisions can affect reproducibility.

We share what is working, what remains experimental, and what we are working toward.

**[Sponsor YSSL on GitHub Sponsors](https://github.com/sponsors/ysslincofficial)** to support our company-level work. For partnership inquiries or other support arrangements, contact [hi@yoursweetspot.life](mailto:hi@yoursweetspot.life).
## License

The original report text, analysis, source files, and rendered report materials in this repository are released under the [MIT License](LICENSE). The MIT license applies to original YSSL project materials; external datasets and software packages remain subject to their applicable terms. Statistics Canada data used here is identified by source table, and its attribution requirements must be retained when the data is reused.
