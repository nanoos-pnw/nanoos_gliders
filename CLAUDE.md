# CLAUDE.md

Processing pipeline for NANOOS glider transects. Pulls glider data from the IOOS NGDAC ERDDAP
(`https://gliders.ioos.us/erddap`), splits each deployment into sections at turning points, and
writes section plots (PNG) plus JSON for the NANOOS Visualization System (NVS).

## Environment

- Conda env `gliders_env` (see `gliders_env.yml`). Python: `C:/Users/APLUser/.conda/envs/gliders_env/python`.
  The `python` on PATH is a different (base anaconda) install — don't use it.
- Windows machine. Use `matplotlib.use('Agg')` when running plotting code non-interactively.
- No test suite. Verify changes by running the pipeline for one transect/deployment and inspecting the output.

## Running

```
python gliders_main.py -t <transect> [--check | --plots | --all] [-d <deployment_id|all>] [--rebuild]
python gliders_check_transect_deployments.py -t <transect>     # find/add/update deployments
python gliders_make_plots.py -t <transect> [-d <deployment_id|all>] [-r]
```

Transect IDs: `washelf`, `LaPush`, `OSU_Trinidad1`, `ooi_ghs`, `ooi_ghd`, `ooi_ns`, `ooi_nd`,
`ooi_coosbay`, `cproof_southern`. Each script keeps its own valid-transect list in `main()` — a new
transect must be added to every list (`gliders_add_transect_deployments.py` does not include
`cproof_southern` yet).

**The `main()` functions email an error report on failure** (via `info_jsons/user_info.json`).
When testing, call the functions directly instead so no email is sent:

```python
import gliders_check_transect_deployments as c; c.check_transect_deployments('cproof_southern')
import gliders_make_plots as m; m.make_plots_for_transect('cproof_southern', '2026_Jul_dfo-colin1142')
```

## Configuration (`info_jsons/`)

- `pathdirs.json` — `outputdir` (where transect output lives, outside the repo), `bathydir`, `bathymetry_file`
  (currently GEBCO_2026, `gebco_2026_n55.0_s35.0_w-135.0_e-122.0.nc`).
- `user_info.json` — email login/password/sender (`email_login`, `email_passwd`, `email_fromaddr`) and the recipient
  of the error and new-deployment emails (`email_toaddr`; falls back to `email_fromaddr` if missing).
  **Never commit the real values**; the committed copy holds placeholders.
  Both files are tracked, so `.gitignore` does not protect them — don't stage them.
- `uav_list.json` — transect list for NVS (`live` and `staging`).
- `transect_waypoints/<transect_id>.json` — known waypoints of a transect line (inshore first). If present,
  turning points come from the waypoint method instead of RDP (see below).

## Output layout (`<outputdir>/<transect_id>/`)

- `glider_info.json` — transect metadata + deployments (`glider_id`, `dataset_id`, `id`, `deployment_active`,
  `plotting_active`, start/end times). `glider_plottinginfo.json` — per-deployment plot settings
  (`latlimmap`, `lonlimmap`, `lonlimtransect`, `depthlimtransect`, `dac_variables`, `variables_*`, `verified`).
  The two files are matched by deployment `id`.
- `json_archive/` — previous copies written before the check script saves.
- `<deployment_id>/deployment_info.json`, `transect_path.png`, `section_X/{section_info.json, scientific/*.png, scientific_data/*_data.json}`.

Deployment IDs are static: `<YYYY_Mon>_<glider>` built from the dataset ID (`make_deployment_id`), e.g.
`2024_May_osu685`, `2015_Jun_ce_312`, `2026_Jan_dfo-marvin1003` (`_2`, `_3` appended on a clash). The ID and
its folder never change — switching to the delayed-mode dataset, updating end times and finishing a deployment
only change the **label** (`2024 May - Ongoing` → `2024 May - 2024 October`). Check "ongoing" via the label,
not the ID. Transects may still hold old date-based IDs (`2024_May_2024_Oct`, `2026_Jul_Ongoing`) until they are
migrated with a local, git-ignored one-time script (`migrate_deployment_ids.py`); never commit that script.

## Pipeline behaviour worth knowing

- After a finished (`deployment_active: false`) deployment is plotted, its `plotting_active` is set to false and
  it is skipped from then on. Re-plot with `-d <deployment_id>` or `-d all`.
- Turning points: transects with a waypoint file (`cproof_southern`, `ooi_*`) use `get_endpts_by_waypoints` —
  dives are projected onto the waypoint line (end legs extended) and turns are along-track peaks with prominence
  ≥ max(`min_turn_km`, `min_turn_fraction` × min(line length, distance covered)); sections stop at the first data
  gap > `max_gap_days`. Other transects (and waypoint failures) use RDP.
- Sections: turning points are the **first sample of a dive** and are shared by adjacent sections (a section's
  last dive contributes only that one sample). This is intended — don't "fix" it.
- Saved sections are reloaded by **timestamp** (`load_turning_points`), not row index. `verified` sections are kept.
- `load_erddap_gliderdata` stable-sorts by `precise_time` and drops duplicate timestamps (C-PROOF lists each
  sample under two adjacent profiles).
- `make_section_data_json` drops any point missing value/depth/lat/lon, so dives without a position are left
  out entirely; bathymetry depth defaults to 3000 m where GEBCO has no value.
- Before plotting a deployment, its `dac_variables` are checked against the ERDDAP dataset's variable list
  (`remove_missing_plot_variables`). Missing ones are dropped (with their `variables_*` entries) from a per-run
  copy only — `glider_plottinginfo.json` is not changed — and `main()` emails `email_toaddr` the dataset and
  missing fields (`send_missing_variables_email`; pass a list as `missing_variables` to collect them when
  calling `make_plots_for_transect` directly, which sends no email).
- `depthlimtransect` = `ceil(0.1*(geospatial_vertical_max + 5))/0.1` (deepest point + 5 m, rounded up to 10 m).
- A transect's **first** deployment takes its map/depth limits and variable list from its own ERDDAP metadata;
  later deployments copy plot settings from the previous one. `variables_limits` are positional and must stay in
  the order temp, sal, dens, do, chl, cdom, bs (`check_default_variable_names` returns that order).

## Transect families

- **NANOOS** (`washelf`, `LaPush`, `OSU_Trinidad1`): datasets found by `glider_id` prefix (`find_glider_datasets`).
- **OOI** (`ooi_*`): searched by line name + "OOI Coastal Endurance", filtered on the `hydrographic_line` attribute.
- **C-PROOF** (`cproof_southern`): searched by "Southern Line" + "C-PROOF", filtered on the `project` attribute.
  Dataset IDs look like `dfo-marvin1003-20260119T0000[-delayed]` (glider ID = everything before the last `-date`).
  Variables are `oxygen_concentration` (µmol/L) and `backscatter_700`; the track goes west of −130°, which the
  GEBCO_2026 file (n55 s35 w−135 e−122) covers; the older 2021/2025 files stop at −130°.

## Conventions

- Code is notebook-derived (`# %%` / `# In[ ]:` cells), uses explicit index loops and `np.where` heavily — match
  the surrounding style rather than refactoring.
- Datetimes in JSON use `'%Y-%m-%dT%H:%M:%SZ'`.
