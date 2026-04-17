## GitHub Actions Pipeline Practice

##  What I did

In this task, I created a simple CI pipeline using GitHub Actions.
The pipeline automatically runs whenever code is pushed to the main branch.

##  How it works

The pipeline performs a few basic steps:

* Checks out the code
* Prints a message
* Runs a step that intentionally fails

##  Why it fails

I used a command (`exit 1`) to make the pipeline fail on purpose.
This helps demonstrate the **Fail Fast** concept, where the pipeline stops immediately if an error occurs.

##  What I learned

* How to create a GitHub Actions workflow
* How pipelines run automatically on code changes
* How fail-fast helps save time by stopping early on errors

##  Note

The failure in this pipeline is expected and done intentionally for learning purposes.
