Guiding principle: We want to never push when the master pipeline is red

Problem: When a build is red for a while, we collectively all start pushing on red

## First-priority reactions to redness:

1. If the fix is clear and attainable promptly, work to produce the fix and get it in
2. If the cause is clear, but the fix less so, revert the offending commit

## Tougher redness situations:

- no singular cause AND diagnosis and fix will not be prompt
- (possibly) infrastructure <--> code interactions; fix will require not just a code change
- (possibly) flaky test; diagnosis may involve running the job multiple times

If we leaving the red job on the main pipeline, it does well to highlight the need that someone needs to address it! And it indicates to other committers: please don't push -- your merges might make it harder to diagnose this failure. But if we have a job that stays red for days and days, we develop "red-blindness": we are slower to react to new failures, because we know that one is already broken. We might decide that it's a known failure, and go on to push on red.

So then, let's say:

- Someone picks up responsibility for the job failure and will address it
- They have considered the first-priority reactions above, and neither fits
- They communicate the gnarly nature of the issue, confirm that they are still looking into it
- They have done preliminary diagnosis, and this failure should not prevent others work from continuing...
    - because it will be a while for the fix
    - because the failure is in a well encapsulated module, unlikely to be interfered with by others' commits

Then that person's objectives are:

- Unblock others from pushing
- Have a space & area to debug, and then demonstrate the fix
- Have an easy way to communicate progress on the fix

## Pause the job (Option 1)

1. http://concourse.ci/fly-pause-job.html
    a. Also pause jobs downstream from your paused job, so that there isn't false confidence in those greens which won't be running.
2. Create a branch from master on which the fix will be developed
3. "Fork the pipeline", running it against your branch (initially, running the same code as master)
    a. name it "paused_job_diagnosis:_<job_name>"
    b. isolate and replicate the failing job
    c. pause other jobs
4. Communicate the above steps 1-3 "I've paused job X because of Y, looking into getting a fix on branch B, and replicating the paused job on a forked pipeline here: URL"

5. Debug and diagnose

6. Rebase the branch against master frequently
    a. We do this because future commits could be causing an additional issue which the test that you've taken out of service uncovers.
7. When you've got the fix, make a pull request. The pipeline (already set to go) should be provided as evidence of effectiveness for the PR to be accepted.
8. When it gets merged, un-pause the job and delete your branch and pipeline

## (Option 2, more drastic): Remove from pipeline altogether

If the job had recently been added to the pipeline, a tough failure to debug suggests that this job should never have been added to the master pipeline. In this case, the right course of action might be effectively a "revert" of adding it to the main pipeline.

1. Revert the commit that added it to the pipeline
    a. Or make a new commit that does the same...
    b. Update master pipeline with the new configuration that does not include the offending job
2. Create a branch from master on which the fix will be developed
    a. Make a first commit on this branch which re-introduces the job into the pipeline.
3. "Fork the pipeline", running it against your branch (initially, running the same code as master)
    a. name it "reverted_job_diagnosis:_<job_name>"
    b. isolate and replicate the failing job
    c. pause other jobs
4. Communicate the above steps 1-3 "I've removed job X because of Y, looking into getting a fix on branch B, and replicating the reverted job on a forked pipeline here: URL"

5. Debug and diagnose

6. Rebase the branch against master frequently
    a. We do this because future commits could be causing an additional issue which the test that you've taken out of service uncovers.
7. When you've got the fix, make a pull request. The pipeline (already set to go) should be provided as evidence of effectiveness for the PR to be accepted.
8. When it gets merged, re-fly the master pipeline and delete your branch and pipeline

## Case study #1: gpperfmon -- flaky-ness on a container

Folks had been working to revitalize the gpperfmon feature and validate it for an upcoming Beta release by adding tests and a new job to the pipeline. gpperfmon gathers state on a timed cycle, and this timing was causing issues on a container. Roughly 1 in 10 jobs were failing.

We could have simply always kicked off a new run when we got a flake. However, we paused the job, and then embarked on refactoring the tests to be less time-sensitive. It took 1-2 days, and then the job is now again un-paused.

### Learnings and observations:

- We could have done Option 2, reverting the commit that put gpperfmon testing into the master pipeline, since it was a relatively new addition.
- We did have a separate pipeline. It had moderate benefits in this situation and was an important part of considering the PR with the fix mergeable.

## Case study #2: ICW on SLES -- Kerberos and other issues

Two tests/features went in almost simultaneously in late March / early April 2017:

- Run ICW against the SLES operating system
- Run a basic verification of Kerberos as part of ICW

Kerberos on SLES broke, and in the following few weeks, people who worked on each half have, in sequence, tried to crack what's proved to be a tough nut. It gets into the infrastructure -- having packages installed on the container images that run the tests.

Compounding the issue: two other test failures were exposed by ICW on SLES while we were still debugging Kerberos on SLES

We've left it red on the master pipeline throughout a span of four weeks, and we've communicated to committers that its redness should not block commits.

### Learnings and observations:

- We should have paused or removed the job much earlier, and we will be doing so now, as diagnosis is still ongoing.
- Keeping it in the master pipeline had the pyrrhic benefit of giving us clear diagnosis of the two other test failures, because the test kept being run and kept failing. Rebasing a test branch frequently would have been the necessary step to get this benefit in the workflow proposed above.
- Leaving it red has led to a slight, subconscious slowing of our reaction to other reds.
- We had expected the glaring red would inspire urgency in getting it fixed. That effect wore off after the first few days.
