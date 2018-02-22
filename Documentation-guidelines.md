# Help pages

## Use of `\code{}`

Common classes and functions should **not** be marked up, unless explicitly referring to the user action of making or calling them. Examples are:
* DataFrame
* list
* character
* data.frame

Classes and functions specifically implemented in _iSEE_ and exported to the user environment _should_ be marked up, for instance:
* `iSEE`
* `ExperimentColorMap`
* `assayColorMap`
* `redDimPlotDefaults`
* `modeGating`

Built-in values _should_be marked-up, examples include:
* `NA_character`
* `NULL`

## `all_memory` / `param_choices `

Note that `param_choices ` is a single-row DataFrame among all of those stored in `all_memory`.

* Refer to `all_memory` as 'settings for each individual panel'.
* By consequence, refer to `param_choices` argument as 'input settings for the current panel' (not 'arguments', not 'plot', as it covers tables as well).