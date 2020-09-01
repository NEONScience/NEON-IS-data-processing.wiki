## Show only your jobs/pipeline/repos
You can pipe the jobs/pipeline/repos output thru grep, like so: 

```
pachctl list pipeline|grep "SENSOR"
```


## Look at logs

Logs will only be written out for pipelines that have the standby option set to false in the pipeline's JSON file (`"standby":false,`). Change this value from `true` as needed, the update your pipeline with:  
`pachctl update pipeline -f ~PATH/TO/PIPELINE/FILE/PIPELINE_FILE.json`

Once your pipeline has started running (or has finished/failed), list the jobs for the pipeline:
`pachctl list job --pipeline=<insert_pipeline_name>`

Which will produce something like:
```
ID                               PIPELINE                  STARTED       DURATION  RESTART PROGRESS  DL UL STATE   
2efb42c31b444f338991b14be0874ad4 pipeline_name             9 minutes ago 4 seconds 0       0 + 5 / 5 0B 0B failure 

```

copy the job ID, and use it in the following:
`pachctl logs --job==<YOUR-JOB-ID-FROM-ABOVE>`

If nothing prints nothing was logged. This could mean things are fine, or you didn't do `"standby":false,`.

**REMEMBER!**: Set standby to true after you are done!

## Look at what your pipeline is doing
using `pachctl inspect pipeline <your_pipeline_name>` lets you see what happened in your pipeline, how it was configured, and sometimes why it failed.  
_From Cove:_ Failure reasons are only printed if the docker container for your pipeline doesn't initialize. If nothing prints there look at the job logs for the pipeline.

## Handling unfinished commits
Sometimes when you try listing the contents of a repo, you see something like the following:
```
$pachctl list file li191r_merge_data_by_location@master
output commit 61bbf204222546d69d463137c3b89466 not finished
```

This means there is at least 1 unfinished commit. This can often be because a job is running somewhere upstream in the pipeline, or it can be because of a hanging commit. I’m not sure what creates the latter, but sometimes it happens. 

The first thing you should do is check the jobs that are running to see if you can explain the unfinished commit(s). If you’re actually waiting for a job to finish, you can always look backward in the commit history by using the ^ operator and putting a number after it to indicate how many commits you want to look backward to a commit that is finished. For example: 
```
pachctl list file prt_merge_data_by_location@master^13
```
This looks at the state of the repo 13 commits prior to the head commit. 

If there are a bunch of unfinished commits at some intermediate stage of the pipeline that you have no explanation for, you need to manually finish them. Look backward in the pipeline until they first appear. You can see if there are unfinished commits using pachctl list commit <pipeline>. For example:
```
$ pachctl list commit li191r_merge_data_by_location@master
REPO                          BRANCH COMMIT                           FINISHED    SIZE     PROGRESS DESCRIPTION
li191r_merge_data_by_location master 61bbf204222546d69d463137c3b89466 -           -        ▇▇▇▇▇▇▇▇
li191r_merge_data_by_location master 6d04713eff774e4abb09c172fd20caed -           -        ▇▇▇▇▇▇▇▇
li191r_merge_data_by_location master 387b60bdad6145d5a3d5f1a631275362 -           -        ▇▇▇▇▇▇▇▇
li191r_merge_data_by_location master ea81d04472b948c4896eff49279d30b4 -           -        ▇▇▇▇▇▇▇▇
li191r_merge_data_by_location master 706c05ad6ee344a0a6706ceb629e974a -           -        ▇▇▇▇▇▇▇▇
li191r_merge_data_by_location master 97aa6fe02a5748059704d48c1e00e021 -           -        ▇▇▇▇▇▇▇▇
li191r_merge_data_by_location master 7875ecf4b460457bb8c9493135a0ebf4 -           -        ▇▇▇▇▇▇▇▇
li191r_merge_data_by_location master 12ddeb0e0c294cafac873a5394514337 -           -        ▇▇▇▇▇▇▇▇
li191r_merge_data_by_location master 177a137763c64ebf86ac7c39f7f953f5 -           -        ▇▇▇▇▇▇▇▇
li191r_merge_data_by_location master ebd5916533124c3d8384dd4c7a1cf839 -           -        ▇▇▇▇▇▇▇▇
li191r_merge_data_by_location master 7af4e88b071042bc86eec5bc19f5c8da -           -        ▇▇▇▇▇▇▇▇
li191r_merge_data_by_location master 458873dbe2bd4f649c24628a1fcffc99 7 days ago  117.7MiB -
li191r_merge_data_by_location master 8ec0e317c5ad4aae940cde597f499bbd 8 days ago  117.7MiB -
li191r_merge_data_by_location master 6b75db8348784f09bb9ea39fc9851174 9 days ago  117.7MiB -
li191r_merge_data_by_location master 303fce68a9254db9bd9d8968167237d7 10 days ago 117.7MiB -
li191r_merge_data_by_location master eb47fc8a31e74e7c8f26100b0bded5ae 11 days ago 117.7MiB -
```

If there is nothing in the Finished column for the row, you have an unfinished commit (lots in this case). So, you need to manually finish each unfinished commit. Do `pachctl finish commit <pipeline>@<commit id>`, starting from the commit farthest back in time until they are all finished. 
Any manually finished commit didn’t complete a job, so the output repo at the that commit will be empty. To get data back at the head commit, update the pipeline with the reprocess flag (`pachctl update pipeline --reprocess -f </PATH/TO/PIPELINESPEC.json>`. 
 

## Deleting pipelines and repos indiscriminately (DON'T DO THIS)
Pachyderm, and common sense, really want you to delete repos 'backwards' from the end of the pipeline to the start. However, you may need to wholesale delete a middle repo. Use the `--force` switch:  
`pachctl delete pipeline [pipeline_name] --force`

This will immediately delete the pipeline, even if there are other pipelines dependent on it. **DON'T DO THIS**. Not only will this break downstream piplines/repos, but a bunch of provenance errors will be created and may not be able to be fixed without wiping away the entire pipeline. I promise, you'll regret it using the --force option.
##
