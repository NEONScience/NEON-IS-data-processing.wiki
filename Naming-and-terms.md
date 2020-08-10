## Contexts

This is a free-from string, describing where the measurement was taken ('tower', 'soil') or the assembly ('single-aspirated'). The location JSON files produced by the [SENSOR]_date_gap_filler_linker module (and stored in the [SENSOR]_date_gap_filler_linker repo) will list a context for the associated CFGLOC, with an entry that looks like:

```
...
                "site": "SCBI",
                "context": "soil",
                "active_periods": [
                    {
...
```


If your sensor only exists at one context, then there may not be a named context in the location JSON.

## Pipelines

##