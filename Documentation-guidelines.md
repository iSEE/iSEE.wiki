# Use of `\code{}`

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

Built-in values _should_ be marked-up, examples include:
* `NA_character`
* `NULL`

# Differences between boxes and panels

Each **panel** refers to a separate plot or table in the UI, of which there are a variety of types (and different numbers of panels for each type). The **boxes** refer to the multiple collapsible parameter boxes within each panel. 

Rather confusingly, the **panels** are implemented using `shinydashboard::box`, while the **boxes** are implemented using the Bootstrap `panel-collapse`. So try not to get mixed up.

# Differences between `all_memory` / `param_choices `

Note that `param_choices ` is a single-row DataFrame among all of those stored in `all_memory`.

* Refer to `all_memory` as 'settings for each individual panel'.
* By consequence, refer to `param_choices` argument as 'input settings for the current panel' (not 'arguments', not 'plot', as it covers tables as well).

# Indexing panel memory

The row index for each panel (i.e., in the corresponding entry of `all_memory`) is denoted with `id`, whereas a general index for looping should be denoted with `i` to avoid confusion.
