# Git Flow
In order to work on this project you will need to understand what the process is for adding content. I have briefly described some of this in the README.md provided in the project. Here is the flow of adding a new feature or fixing a bug.

master => 
  - Create Branch (`git co -b featureOrIssue`) 
    - Do dev work (add tests where needed)
    - Commit as many times as needed (`git add -A` or `git add -p` then `git commit -m "what work I did #issueNumber"`)
    - Push data to repo for build server tests (`git push origin branchName`)
    - Wait for Build to pass on Travis Ci
  - Create Pull request on Github
    - Make sure it is being merged into master `master from branchName`
  - Code review will occur
    - Changes may be needed
  - <= Branch is merged to master when build is green