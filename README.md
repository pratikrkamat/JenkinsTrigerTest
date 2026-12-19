# Jenkins Trigger Test

Practice repository for testing Jenkins build triggers.

## What It Does
The `Jenkinsfile` is a trigger-only file: it exists so a Git commit starts
a Jenkins job. It doesn't contain build, test or deploy stages.
The test files are edited only to create commits that fire the trigger.

## Files
| File | Purpose |
|---|---|
| Jenkinsfile | Trigger file that starts the Jenkins job |
| testfile.txt, testfile2.txt | Dummy files edited to generate commits |

## What I Learned
- How Jenkins build triggers work
