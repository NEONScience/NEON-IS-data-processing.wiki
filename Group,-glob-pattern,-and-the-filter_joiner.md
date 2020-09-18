The glob pattern for two or more repos defines how they should be joined.

As an example standing up `tempSurfacewater_statistics_uncertainty_group` pipeline joins the `tempSurfaceawter_qaqc_plausibility`, `tempSurfacewater_context_filter`, and `tempSurfacewater_regularized_uncertainty_data` repos.

These input repos are organized as `/prt/yyyy/mm/dd/cfgloc/yadayada`

To define a join on year, month, and date, the input specs would look like
`- pfs:`
      `name: STATISTICS_PATH`
      `repo: tempSurfacewater_qaqc_plausibility`
      `glob: /prt/(*)/(*)/(*)`
      `joinOn: $1/$2/$3`
      `empty_files: true`

Note that the year, month, and date directories are stars enclosed by parentheses. The parentheses denote that these sub-directories will be joined
The `joinOn` lists the order in which these directories will be joined, so in this case, joining follows the order of year, month, then date.

Ideally, you join at the coarsest level possible so that the `filter_joiner` may perform the specific filtering operations as defined by the portion of your pipeline spec (e.g. `tempSurfacewater_statistics_uncertainty_group.yaml`).

`env:`
   `CONFIG:`
   `---`
   `input_paths:`
      `- path:`
            `name: STATISTICS_PATH`
            `# Filter for data directory`
            `glob_pattern: /pfs/STATISTICS_PATH/prt/*/*/*/*/data/**`
            `# Join on context group (already joined below by day)`
            `join_indices: [7]`

 


Make sure that your glob pattern mimics what is really in your repo. In the above example, `/pfs/STATISTICS_PATH/prt/` is followed by four sub-directories, then `/data`, then everything else after that denoted as `/**`. Those four `/*/*/*/*` represent year, month, day, and cfgloc. Suppose you had some other directory between `/cfgloc` and `/data`, such as a `/context`. You must make sure that the `/context` component is appropriately reflected, e.g. `/pfs/STATISTICS_PATH/prt/*/*/*/*/data/**`
