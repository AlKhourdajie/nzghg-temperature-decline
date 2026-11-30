# FaIR runner toolkit

`FaIR_runner_toolkit.ipynb` runs the climate emulator FaIR (Finite-amplitude Impulse Response model) for any set of pathways. An emulator is a simple climate model calibrated to the assessed climate response. The toolkit takes complete emissions (every species FaIR needs) in the format of the Integrated Assessment Modeling Consortium (IAMC). As an option, it harmonises them to the historical emissions of the FaIR calibration (adjusts them to the level of that history in a base year). It runs the calibrated, constrained FaIR ensemble, whose members are the parameter sets of the calibration, and saves the outputs. It can be reused in other projects. Every path and option sits in the USER SETTINGS cell at the top. The cell is tagged `parameters` for papermill, a tool that runs a notebook with given parameters.

## Where the code comes from

The notebook is written close to the fair-calibrate scripts (the code that produced calibration v1.6.1), so that the two can be compared line by line. The table gives the source of each section of the toolkit.

| Toolkit section | Source |
|---|---|
| 4) Harmonisation | `input/fair-2.2.4/v1.6/rcmip3.0.0/calibration/04_harmonize-ssps-2023.py`: `harmonise_all` of aneris (the harmonisation package), history `historical_emissions_1750-2023_cmip7.csv`, harmonisation year 2023, the same method overrides (the harmonisation methods set by species), history up to 2023 followed by the harmonised pathway from 2024 |
| 5) FaIR runs | `input/fair-2.2.4/v1.6/rcmip3.0.0/constraining/07_constrained-ssp-projections.py` and the FaIR documentation's example of the calibrated, constrained ensemble: `FAIR(ch4_method="Thornhill2021")`, Irrigation forcing removed, Land use forcing calculated, solar and volcanic forcing scaled per member, `fill_species_configs`, `override_defaults`, `initialise`, `run` |

The toolkit differs from the scripts in three ways. The pathways run in batches (`BATCH_SIZE`) to fit the memory of a laptop. Inputs are mapped to FaIR species through a variable map, a table from input variables to FaIR species and units. The outputs are written to netCDF, a common file format for scientific data. It leaves emissions that are already harmonised unchanged.

## Calibration files

The eleven files of fair calibration v1.6.1 (Smith, 2026) carry the licence CC-BY-4.0, the Creative Commons Attribution licence. They are fetched from the Zenodo record by DOI (10.5281/zenodo.23208444) with pooch, as the FaIR documentation does. The Python package pooch downloads data files and keeps a local copy. The files are checked against the MD5 sums of the record (codes computed from the contents of each file). They are cached outside the repository, in the cache folder of pooch. Set `CALIBRATION_DIR` to a local folder holding the same files to run without a network connection. The MD5 sums are checked either way.

## Outputs

- `harmonise_only`, and `run` with `HARMONISE = True`: `<OUTPUT_LABEL>_harmonised_emissions_<first>-<last>.csv` (FaIR species and units), `<OUTPUT_LABEL>_input_emissions_fair_units.csv` and `<OUTPUT_LABEL>_harmonisation_year_check.csv`.
- `run` with `OUTPUT_SET = "full"` (default):
  - `<OUTPUT_LABEL>_batch<NNN>.nc`, one per batch, with the variables chosen in `VARIABLES_TO_SAVE`. These are surface temperature, effective radiative forcing by species and in total, CO2, methane (CH4) and nitrous oxide (N2O) concentrations, ocean heat content change, CO2 airborne fraction and emissions. Effective radiative forcing is the change of the Earth's energy balance that a species causes. The airborne fraction is the share of emitted CO2 that stays in the atmosphere.
  - `<OUTPUT_LABEL>_temperature_quantiles.csv`, relative to 1850 to 1900, with the timebounds (the boundaries of FaIR's annual time steps) weighted as in the calibration script.
  - `<OUTPUT_LABEL>_batch_log.csv`, with the time, memory and file size per batch.
- `run` with `OUTPUT_SET = "temperature"`: `<OUTPUT_LABEL>.nc` alone. It holds the surface temperature of every pathway and member relative to `TEMPERATURE_BASELINE`, annual (timebounds) from `STORED_FIRST_YEAR` to `END_YEAR`, as single-precision numbers (float32) compressed with zlib. The time and memory per batch are printed. The file takes about 0.9 MB per pathway for 500 members from 2000 to 2500.

Every batch is checked for missing values in the surface temperature, the greenhouse gas concentrations and the methane lifetime factor. This factor (`alpha_lifetime` of CH4) scales the lifetime of methane. It is checked on every timebound where FaIR computes it. FaIR fills the factor at the start of each time step, so it leaves the final timebound empty. One missing value stops the run. The check concerns the fault fixed in FaIR v2.2.5, in which the term inside the methane lifetime factor could go negative.

## Internal variability

Calibration v1.6.1 sets `stochastic_run` to True for every member, with a fixed seed per member (`05_dump-calibration.py`). By default the temperature of each member therefore includes FaIR's stochastic internal variability (random fluctuations that the climate system produces on its own), as in `07_constrained-ssp-projections.py`. `STOCHASTIC_RUN = False` switches it off for every member. The runs then give the forced response (the response to the forcing alone). The calibration's own runs of the 1pctCO2 experiment (`parallel_1pct.py`), in which the CO2 concentration rises by 1% per year, do the same. `None` (the default) keeps the calibration's setting.

## Solar forcing

The solar forcing of the calibration (`solar_forcing_timebounds_cmip7.csv`) is expressed as the difference from its 1850 to 2019 mean. It holds the solar cycles of the seventh phase of the Coupled Model Intercomparison Project (CMIP7) to 2300. From 2301 it is zero. `SOLAR_ZERO_FROM = None` (the default) keeps the series as it is. A year, for example `SOLAR_ZERO_FROM = 2025`, keeps the series up to the timebound of the year before. From the timebound of that year to the end of the run, the series is set to zero, its long-term mean. This happens before the scaling by member, and in the same way for every pathway. The solar cycles would otherwise tie a change of warming after a year that differs by pathway to the calendar year. The notebook prints a check of the series that it passes to FaIR. The volcanic forcing stays as it is.

## Files

| File | What it is |
|---|---|
| `FaIR_runner_toolkit.ipynb` | The toolkit |
| `README.md` | This file |
| `environment.yml` | The environment `nzghg-fair` (python 3.11.10, fair 2.2.4, aneris-iamc 0.3.1 and pooch, with OpenBLAS, a library of linear algebra routines, on one thread) |
| `variable_maps/variable_map_ar6_infilled.csv` | Infilled emissions of the Sixth Assessment Report of the Intergovernmental Panel on Climate Change (IPCC AR6), the output of the AR6 infilling toolkit (prefix `AR6 climate diagnostics|Infilled|Emissions|`), to FaIR species |
| `variable_maps/variable_map_scenariomip_cmip7_markers.csv` | Marker scenarios of ScenarioMIP-CMIP7 (the Scenario Model Intercomparison Project of CMIP7), v0.2 (prefix `Climate Assessment|Harmonized and Infilled|Emissions|`) |
| `variable_maps/variable_map_fair_names.csv` | Files already in FaIR species names and units (identity map, which keeps every name and unit) |

Each variable map has the columns `iamc_variable`, `iamc_unit`, `fair_specie`, `fair_unit`, `factor`, `note`. FaIR units are those of the calibration history, with `kt HFC4310/yr` written `kt HFC4310mee/yr` as in the calibration script. A row with an empty `fair_specie` is read and dropped (Halon-1202, which calibration v1.6.1 leaves out).

## How to run

```
conda env create -f environment.yml
conda activate nzghg-fair
papermill FaIR_runner_toolkit.ipynb out.ipynb -p INPUT_FILE my_emissions.csv -p VARIABLE_MAP_FILE variable_maps/variable_map_ar6_infilled.csv -p RUN_MODE run
```

You can also open the notebook in Jupyter, edit the USER SETTINGS cell and run all cells. One pathway with 500 members from 1750 to 2500 takes about 1.8 GB of memory while FaIR runs. Choose `BATCH_SIZE` accordingly.

Settings used in this project (run from this folder, `--cwd toolkits/fair_runner`):

| Run | Settings |
|---|---|
| FaIR runs of the cases after the net zero greenhouse gas (GHG) year | `INPUT_FILE ../../data/restricted/work/extensions_floor/<ensemble>_<case>.csv.gz` (written by `03_extensions.ipynb` with black carbon and organic carbon held at or above their 1750 values), `VARIABLE_MAP_FILE variable_maps/variable_map_fair_names.csv`, `MISSING_SPECIES_RULE error`, `HARMONISE False`, `RUN_MODE run`, `START_YEAR 1750`, `END_YEAR 2500`, `BATCH_SIZE 1`, `STOCHASTIC_RUN False`, `SOLAR_ZERO_FROM 2025`, `OUTPUT_SET temperature`, `OUTPUT_DIR ../../data/restricted/fair/floor_constant_solar`, `OUTPUT_LABEL <ensemble>_<case>`. The runs cover ten files. The AR6 pathways of categories C1 to C3 (warming limited to 2°C with a likelihood above 67%, or lower) run with the four cases. Those of categories C4 and C5 (2°C and 2.5°C, respectively, with a likelihood above 50%) and the ScenarioMIP-CMIP7 markers run with the frozen case and the two variants of the absolute zero case. The README at the root of the repository describes the cases |

## Reference

Smith, C. (2026). fair calibration data (Version 1.6.1) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.23208444
