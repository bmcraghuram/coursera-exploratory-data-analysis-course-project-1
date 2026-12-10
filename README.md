# Household electricity consumption — exploratory analysis

**Historical coursework | R visualization and time-series exploration**

## Question
How does measured household electricity consumption vary across two days, 1–2 February 2007?

## Data
The course uses the [UCI Individual Household Electric Power Consumption dataset](https://archive.ics.uci.edu/dataset/235/individual+household+electric+power+consumption). The raw file is not committed at the required local path.

## Reproduction
1. Install R.
2. Obtain the source dataset under its applicable terms and extract `household_power_consumption.txt` into `data/` in the repository.
3. Open R in the repository root.
4. Run each script separately:
   ```r
   for (i in 1:4) source(paste0("plot", i, ".R"))
   ```
5. Inspect the regenerated PNGs. The scripts parse timestamps and coerce power/voltage readings to numeric; inspect missing-value warnings.

## Outputs
| Script | Visualization |
| --- | --- |
| [plot1.R](plot1.R) | [Active power histogram](plot1.png) |
| [plot2.R](plot2.R) | [Active power over time](plot2.png) |
| [plot3.R](plot3.R) | [Energy submetering series](plot3.png) |
| [plot4.R](plot4.R) | [Multi-panel electrical measurements](plot4.png) |

![Archived active power histogram](plot1.png)

## Scope
Two days from one household provide descriptive evidence, not generalizable forecasting or causal findings. The original course specification is preserved in Git history; [upstream assignment](https://github.com/rdpeng/ExData_Plotting1). No fresh execution or original research claim.
