# DOCS

## Public interface
HTTP API endpoints exposed by `eradication_data_requirements.api:api`.

### POST /compute_instantaneous_and_cumulative_cpue
Compute instantaneous and cumulative CPUE from uploaded capture/effort data.
- Parameters: `input_path` (CSV file upload), `resolution` (form field: `monthly`, `season`, or `flight`).
- Returns: JSON object with `cpue` (list), `cumulative_cpue` (list), and `time` (list).

### POST /write_bootstrap_progress_intervals_json
Return bootstrap progress intervals computed from a time series.
- Parameters: `input_path` (CSV file upload), `bootstrapping_number` (form field, integer).
- Returns: JSON object containing bootstrap interval results (includes `intervals`).

### POST /write_aerial_monitoring
Return aerial-monitoring population summary from uploaded data.
- Parameters: `input_path` (CSV file upload), `bootstrapping_number` (form field, integer).
- Returns: JSON object with monitoring totals (includes `total`).

### POST /filter_by_method
Filter records by removal method.
- Parameters: `input_path` (CSV file upload), `method` (form field, string).
- Returns: JSON array of filtered records.

### POST /write_population_status_from_mixed_methods
Combine population-status distributions from two hunting methods.
- Parameters: `first_method_status` (JSON file upload), `second_method_status` (JSON file upload).
- Returns: JSON object with combined status (includes `remanentes`, `capturas`, `remanentes_distribution`).

### POST /plot_cumulative_series_cpue_by_flight
Plot cumulative/instantaneous CPUE series grouped by flight.
- Parameters: `file` (CSV file upload), `format` (form field, image format).
- Returns: Image response (`image/{format}`).

### POST /plot_cumulative_series_cpue_by_season
Plot cumulative/instantaneous CPUE series grouped by season.
- Parameters: `file` (CSV file upload), `format` (form field, image format).
- Returns: Image response (`image/{format}`).

### POST /plot_cumulative_cpue_time_series
Plot cumulative/instantaneous CPUE time series from pre-computed CSV data.
- Parameters: `file` (CSV file upload), `format` (form field, image format).
- Returns: Image response (`image/{format}`).

### POST /plot_comparative_yearly_cpue
Plot comparative yearly CPUE for Socorro and Guadalupe datasets.
- Parameters: `socorro_file` (CSV file upload), `guadalupe_file` (CSV file upload), `format` (form field, image format).
- Returns: Image response (`image/{format}`).

### POST /write_population_status
Estimate population status from uploaded eradication data.
- Parameters: `file` (CSV file upload), `bootstrapping_number` (form field, integer).
- Returns: JSON object with population status (includes `n0` and `remanentes`).

### POST /write_effort_and_captures_with_probability
Return effort/capture records with progress probability.
- Parameters: `file` (CSV file upload), `bootstrapping_number` (form field, integer), `window_length` (form field, integer), `resolution` (form field, integer, optional; defaults to `window_length`).
- Returns: Streamed JSON array of records with `Fecha`, `Esfuerzo`, `Capturas`, and `prob`.

### POST /write_probability_figure
Plot progress probability from uploaded CSV.
- Parameters: `file` (CSV file upload).
- Returns: PNG image response (`image/png`).

### POST /plot_custom_cpue_vs_cum_captures
Plot CPUE vs cumulative captures using a custom plot configuration.
- Parameters: `file` (CSV file upload), `config` (JSON file upload), `format` (form field, image format; default `png`).
- Returns: Image response (`image/{format}`).

### POST /plot_cpue_vs_cum_captures
Plot CPUE vs cumulative captures.
- Parameters: `file` (CSV file upload), `format` (form field, image format; default `png`).
- Returns: Image response (`image/{format}`).

### POST /plot_comparative_catch_curves
Plot comparative catch curves for Socorro and Guadalupe datasets.
- Parameters: `socorro_file` (CSV file upload), `guadalupe_file` (CSV file upload), `format` (form field, image format; default `png`).
- Returns: Image response (`image/{format}`).
