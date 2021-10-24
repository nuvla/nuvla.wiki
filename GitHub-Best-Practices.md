To ensure traceability of changes to the code, adequate review, systematic testing, and automated artifact creation, the following workflow is recommended:

 1. Create a GitHub issue that describes the problem or expected change.  This should be created in the repository in which the majority changes are likely to be needed. General changes that touch many repositories can be added to the nuvla/nuvla repository.
 2. Create a branch that will contain your changes. Provide a **descriptive name** for the branch in **kebab-case**.  (This is needed to provide a 1-to-1 mapping to generated tags in Docker Hub.) Specifically, do not use a prefix like "feature/" or "#123", as we have in the past.
 3. Create a GitHub pull request from the branch. In the description, **be sure to include a line that contains "connected to #123"**, where the number is the initial GitHub issue.  You can link to issues in other repositories with the syntax "nuvla/nuvla#123".
 4. Another developer, should review the changes made and ensure that all of the Travis CI builds for the branch/PR succeed.
 5. If the change requires integration testing, then the appropriate containers should be deployed and tested. 
 6. After the change has passed the review, merge the changed to master with the "Squash and Merge" option on GitHub and then **delete the branch**. 
 7. Verify that the automated builds on master all pass.
 8. For repositories that create containers, go to the Docker Hub "nuvladev" repository and **remove the container(s) that correspond to the delete branch**. 
 9. Relax, get a tasty beverage, then choose a new challenge!
