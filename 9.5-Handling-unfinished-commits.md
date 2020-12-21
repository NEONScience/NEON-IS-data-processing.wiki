
Sometimes when you try listing the contents of a repo, you see something like the following:
```
$pachctl list file li191r_merge_data_by_location@master
output commit 61bbf204222546d69d463137c3b89466 not finished
```

This means there is at least 1 unfinished commit. This can often be because a job is running somewhere upstream in the pipeline, or it can be because of a hanging commit. I’m not sure what creates the latter, but sometimes it happens. 

The first thing you should do is check the jobs that are running to see if you can explain the unfinished commit(s). If you’re actually waiting for a job to finish, you can always look backward in the commit history by using the ^ operator and putting a number after it to indicate how many commits you want to look backward to a commit that is finished. For example: 
```
pachctl list commit prt_merge_data_by_location@master^13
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

If there is nothing in the Finished column for the row, you have an unfinished commit (lots in this case). So, you need to manually finish each unfinished commit. There are a couple options here. 
1. Do `pachctl finish commit <pipeline>@<commit id>`, starting from the commit farthest back in time until they are all finished. 
Any manually finished commit didn’t complete a job, so the output repo at the that commit will be empty. If you do this all the way to the head commit (top of the commit list), you'll need to update the pipeline with the reprocess flag (`pachctl update pipeline --reprocess -f </PATH/TO/PIPELINESPEC.json>`. Sometimes you won't need to manually delete all those commits because it was a particular unfinished commit that was hanging everything up. So it's good to check the jobs to see if manually finishing a particular commit got things moving again.
2. If you don't want to waste all that time doing option 1 and you don't mind reprocessing all the data, you can always shortcut this process by updating the pipeline with the reprocess flag. It will close out all those unfinished commits and create a new commit at the top that should kick off a job (so long as there are no hanging commits in the upstream pipelines). `pachctl update pipeline --reprocess -f </PATH/TO/PIPELINESPEC.json>`
 
Hopefully clearing up the unfinished commits where they first appear resolves the stoppage in the pipeline and things start moving again. If things are really messed up, you may have to march forward through the downstream pipelines and repeat this process.