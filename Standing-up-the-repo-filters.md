## What we're trying to do 

After the `context_filter` step (or the `date_gap_filler_linker` step, if you are able to skip the `context_filter` module), most DAGs have different data components being split out into their own repos, to be handled on their own. Up to this point, the pipeline is usually a straight line, with sub directories for location, uncertainty, flags, and data being carried along at each step. Here, those sub directories are broken out into their own repos:
```
                        +--> [SHORT-NAME]_flags ----> flags repo
                        |
                        +--> [SHORT-NAME]_location ----> location repo
                        |
context_filter repo ----+--> [SHORT-NAME]_calibrated_data ----> calibrated_data repo
                        |
                        +--> [SHORT-NAME]_uncertainty ----> uncertainty repo

```

Your pipeline may need a different set of output repos than are shown above; [consult your DAG](https://wiki.eco.neoninternal.org/display/ci/repo+structure+ideas) to be sure.

Each of the [SHORT-NAME]_[DATA_TYPE] modules shown in the simplistic diagram above will need to be created and stood up. There are several different existing modules to use as templates:

1. [[SHORT-NAME]_calibrated_data](https://github.com/NEONScience/NEON-IS-data-processing/wiki/Standing-up-the-repo-filters#short-name_calibrated_datajson)
1. [[SHORT-NAME]_calibrated_flags](https://github.com/NEONScience/NEON-IS-data-processing/wiki/Standing-up-the-repo-filters#short-name_calibrated_flagsjson)
1. [[SHORT-NAME]_locations](https://github.com/NEONScience/NEON-IS-data-processing/wiki/Standing-up-the-repo-filters#short-name_locationsjson)
1. [[SHORT-NAME]_uncertainty_coefficients](https://github.com/NEONScience/NEON-IS-data-processing/wiki/Standing-up-the-repo-filters#short-name_uncertainty_coefficientsjson)
1. [[SHORT-NAME]_uncertainty_data](https://github.com/NEONScience/NEON-IS-data-processing/wiki/Standing-up-the-repo-filters#short-name_uncertainty_datajson)

If you develop another pipeline component for this step that isn't listed here, please add it to this page as a template for others.

## Templates

In the templates below, you'll need to replace [SHORT-NAME] with your camelCase data product short name, and replace [INPUT-REPO] with either `[SENSOR]_date_gap_filler_linker` or `[SENSOR]_context_filter`, depending on if you needed to use the `context_filter` in your pipeline.

> REMEMBER: Your pipeline may require modifications in the below module templates, or different modules. Make sure you understand what your pipeline needs and what each module does before standing them up. 

### [SHORT-NAME]_calibrated_data.json
```

```

### [SHORT-NAME]_calibrated_flags.json
```

```
### [SHORT-NAME]_locations.json
```

```

### [SHORT-NAME]_uncertainty_coefficients.json
```

```

### [SHORT-NAME]_uncertainty_data.json