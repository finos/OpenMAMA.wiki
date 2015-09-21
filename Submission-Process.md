> This is a work-in-progress. We are currently re-evaluating the process for submission after moving the repository to GitHub.

Going forward, the preferred method for submitting code to OpenMAMA will be through GitHub's *pull request* feature.

For anyone not used to this workflow, a great tutorial example can be seen [here](http://yangsu.github.io/pull-request-tutorial/). 

To summarize:
* Fork the OpenMAMA repository to your own user acount.
* On your own fork create a feature branch for your changes branching ***from the next branch***. This is important to isolate your changes making the review and acceptance process easier to maintain.
* Commit as many times as you want to your feature branch. 
* Build and test your changes. The [[unit tests|Testing OpenMAMA]] should run cleanly** at least. Basic pub/sub tests should be run also (see the **[[Quick Start Guide]]** for examples of what to run).
* Once you're happy with your changes *and have tested them* open a pull request against the **OpenMAMA/next** branch.

NOTES:
* Pull requests raised against the **OpenMAMA master branch** will not be accepted.
* Similarly, **feature branches based off of the wrong branch** will not be accepted either.
* Your changes should be tested by **running the unit tests** at a bare minimum before opening the pull request.