# Help pages

## Use of `\code{}`

References to common R classes should **not** be marked up. Examples are:
* list
* character
* data.frame

Bioconductor- or _iSEE_-specific classes should be marked up with `\linkS4class` upon their first mention in a given documentation page. This includes:
* `DataFrame`
* `SummarizedExperiment`
* `ExperimentColorMap`
* `SingleCellExperiment`

All functions _should_ be marked up, for instance:
* `iSEE()`
* `assayColorMap()`
* `redDimPlotDefaults()`
* `modeGating()`
* `ExperimentColorMap()` (i.e., the constructor for the ECM)

Built-in values _should_be marked-up, examples include:
* `NA_character`
* `NULL`

## `all_memory` / `param_choices `

Note that `param_choices ` is a single-row DataFrame among all of those stored in `all_memory`.

* Refer to `all_memory` as 'settings for each individual panel'.
* By consequence, refer to `param_choices` argument as 'input settings for the current panel' (not 'arguments', not 'plot', as it covers tables as well).