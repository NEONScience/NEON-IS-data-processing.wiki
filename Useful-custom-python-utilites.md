To stand up an entire dag, navigate your terminal to the `NEON-IS-data-processing/utilities/` directory and insert the following command into your terminal (after editing the user directory). Note that you cannot use the `~/` shortcut for your home user directory. Use the full paths.

```python3 -B -m dag.create_dag --end_node_spec=/home/NEON/glitt/R/NEON-IS-data-processing-glitt/pipe/tempSpecificDepthLakes/tempSpecificDepthLakes_qaqc_plausibility.yaml --spec_dir=/home/NEON/glitt/R/NEON-IS-data-processing-glitt/pipe/tempSpecificDepthLakes/```

If the DAG has a lot of branching you may see some “not found” mentions of missing pipelines in the log. If you see them just run the script again until they disappear.