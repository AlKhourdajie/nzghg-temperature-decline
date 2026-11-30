# AR6 infilling toolkit

`AR6_infilling_toolkit.ipynb` takes native emissions (the emissions as the models reported them, region World) for any set of pathways. The input follows the format of the Integrated Assessment Modeling Consortium (IAMC). The toolkit returns the emissions of every species, harmonised and infilled as in the Sixth Assessment Report of the Intergovernmental Panel on Climate Change (IPCC AR6). Harmonisation adjusts the emissions to a common historical level in 2015. Infilling completes them with the species that a model leaves out. The toolkit follows the climate assessment workflow of Working Group III (WGIII) of AR6 (Kikstra et al., 2022), as implemented in the `climate-assessment` package. It can be reused in other projects. Every path and option sits in the USER SETTINGS cell at the top. The cell is tagged `parameters` for papermill, a tool that runs a notebook with given parameters.

## Where the code comes from

The steps and function names are those of `climate-assessment` 0.1.1. The notebook can therefore be read side by side with the package's documentation (https://climate-assessment.readthedocs.io), its example notebook `notebooks/run-example-custom.ipynb` and its command `harmonize-and-infill`. The package uses aneris for harmonisation and silicone for infilling. Each step of the toolkit uses these functions of the package:

| Toolkit step | Package function |
|---|---|
| Load and reduce to basic columns | `pyam.IamDataFrame`, `climate_assessment.utils.columns_to_basic` (as in `cli._load_emissions_convert_to_basic`) |
| Input checks | `climate_assessment.checks.perform_input_checks(..., lead_variable_check=True)` (as in `cli._input_checks`) |
| Harmonisation to 2015 | `climate_assessment.harmonization.run_harmonization(df, instance="ar6", prefix=...)` |
| Infilling | `climate_assessment.infilling.run_infilling(harmonized, prefix=..., database_filepath=..., start_year=2015)` |
| Post-infilling checks | `climate_assessment.infilling.postprocess_infilled_for_climate` |
| Aggregate of the greenhouse gases (GHG) of the Kyoto Protocol with AR6 GWP100, the 100-year Global Warming Potentials of AR6 | `climate_assessment.utils.add_gwp100_kyoto_wrapper(..., gwps=["AR6GWP100"])` (as in `postprocess.do_postprocess`) |

The middle four steps are the body of `climate_assessment.harmonization_and_infilling.harmonization_and_infilling`. The toolkit runs them batch by batch and prints counts and checks after each step. The package code is used unchanged.

## Species the workflow returns

Every pathway leaves the workflow with the 52 species below under `AR6 climate diagnostics|Infilled|Emissions|`, in every year from 2015 to 2100. A species that the model reports is harmonised and kept. A species that the model leaves out is infilled. The lead variable, from which the infilling infers the other species, is `Emissions|CO2|Energy and Industrial Processes` (or total `Emissions|CO2`).

| Species (`Emissions|...`) | Method when the pathway leaves it out | Database |
|---|---|---|
| CO2\|Energy and Industrial Processes | quantile rolling windows, only when total CO2 is reported without it (CO2\|AFOLU, from agriculture, forestry and other land use, is then total minus energy and industrial processes) | AR6 infiller database |
| BC (black carbon), CH4, CO2\|AFOLU, CO, N2O, NH3, NOx, OC (organic carbon), Sulfur, VOC (volatile organic compounds) | quantile rolling windows (silicone `QuantileRollingWindows`), from the database pathways whose lead emissions are close to those of the pathway | AR6 infiller database |
| HFC\|HFC134a, HFC\|HFC143a, HFC\|HFC227ea, HFC\|HFC23, HFC\|HFC32, HFC\|HFC43-10, HFC\|HFC245ca, HFC\|HFC125, SF6, PFC\|CF4, PFC\|C2F6, PFC\|C6F14 | closest pathway by root-mean-square difference (silicone `RMSClosest`) | AR6 infiller database |
| CCl4, CFC11, CFC113, CFC114, CFC115, CFC12, CH2Cl2, CH3Br, CH3CCl3, CH3Cl, CHCl3, HCFC141b, HCFC142b, HCFC22, HFC\|HFC152a, HFC\|HFC236fa, HFC\|HFC365mfc, Halon1202, Halon1211, Halon1301, Halon2402, NF3, PFC\|C3F8, PFC\|C4F10, PFC\|C5F12, PFC\|C7F16, PFC\|C8F18, PFC\|cC4F8, SO2F2 | closest pathway by root-mean-square difference (silicone `RMSClosest`) | CMIP6 SSP database shipped with climate-assessment (`cmip6-ssps-workflow-emissions.csv`), with the Shared Socioeconomic Pathways (SSPs) of the sixth phase of the Coupled Model Intercomparison Project (CMIP6) |

HFC, PFC, CFC and HCFC stand for hydrofluorocarbons, perfluorocarbons, chlorofluorocarbons and hydrochlorofluorocarbons, respectively. `HFC|HFC245ca` is the workflow's label for HFC-245fa. It is zero in every year with the AR6 infiller database, which lacks an HFC-245 series.

## Inputs

- Native emissions in IAMC format, region World.
- The AR6 infiller database: "Infiller database for silicone: IPCC AR6 WGIII version" (Kikstra et al., 2022, DOI 10.5281/zenodo.6390768). The record is restricted. The user downloads the file from the AR6 Scenario Explorer, which needs a login, under the licence of the AR6 Scenario Explorer. In this repository the file sits in `data/restricted/inputs/ar6_infiller_db/`, which is excluded from version control.

## Files

| File | What it is |
|---|---|
| `AR6_infilling_toolkit.ipynb` | The toolkit |
| `README.md` | This file |
| `environment.yml` | The environment `nzghg-infilling`: python 3.9, climate-assessment 0.1.1, aneris 0.3.1, silicone 1.2.1, openscm-runner 0.9.1, pyam-iamc 1.4.0 (the versions used in AR6), with conda-forge packages of spring 2022 and globalwarmingpotentials 0.9.3 |

## How to run

```
conda env create -f environment.yml
conda activate nzghg-infilling
papermill AR6_infilling_toolkit.ipynb out.ipynb -p INPUT_EMISSIONS_FILE my_native_emissions.csv -p KEY_STRING my_run
```

Settings used in this project (run from the repository root, with the input file that `01_scenario_selection.ipynb` writes):

```
papermill toolkits/ar6_infilling/AR6_infilling_toolkit.ipynb out.ipynb -k python3 --cwd . \
  -p INPUT_EMISSIONS_FILE data/restricted/work/ar6_native_emissions_for_infilling.csv \
  -p INFILLING_DATABASE data/restricted/inputs/ar6_infiller_db/1652361598937-ar6_emissions_vetted_infillerdatabase_10.5281-zenodo.6390768.csv \
  -p OUTDIR data/restricted/work/ar6_infilling -p KEY_STRING ar6 -p SCENARIO_BATCH_SIZE 250
```

INPUTCHECK true, PREFIX "AR6 climate diagnostics", HARMONIZATION_INSTANCE "ar6" and GWPS ["AR6GWP100"] are the defaults. Without a scenario list the toolkit takes every pathway of the input file, here the 334 selected pathways. A run takes about 4 seconds per pathway on a laptop.

This environment has a known fault on Windows. With MKL (a library of basic linear algebra subprograms, BLAS) and the OpenMP runtime of llvm-openmp 23.1.4, any multi-threaded BLAS call stops Python (code 0xc06d007f). The AR6 workflow makes no such call. The environment is therefore kept as it was run. If a later version of the workflow makes one, set `MKL_THREADING_LAYER=SEQUENTIAL` or switch the environment to OpenBLAS, another BLAS library, as the FaIR environments do.

## Outputs

- `<OUTDIR>/<KEY_STRING>_harmonized_infilled.csv` (the package's file name): the checked input, the harmonised emissions (`AR6 climate diagnostics|Harmonized|...`) and the infilled emissions (`AR6 climate diagnostics|Infilled|...`), annual from 2015 to 2100. The file also holds the Kyoto GHG aggregate under AR6 GWP100, the only GWP metric that the toolkit computes.
- The check files of `perform_input_checks`.
- `<KEY_STRING>_removed_pathways.csv`.
- `<KEY_STRING>_batch_log.csv`.

In this project these are intermediate files. `02_net_zero_years.ipynb` stores the emissions of the 334 pathways. The rest is removed.

## Reference

Kikstra, J. S., Nicholls, Z. R. J., Smith, C. J., Lewis, J., Lamboll, R. D., Byers, E., et al. (2022). The IPCC Sixth Assessment Report WGIII climate assessment of mitigation pathways: From emissions to global temperatures. Geoscientific Model Development, 15, 9075–9109. https://doi.org/10.5194/gmd-15-9075-2022
