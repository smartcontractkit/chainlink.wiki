### Development Workflow:

1. Check the top of the Backlog in [Tracker](https://www.pivotaltracker.com/n/projects/2129823).
2. If the story has any Blockers listed, or someone else is listed as the Owner of the story, skip that story.
3. Take the top story that you are capable of completing, and mark it as started.
4. When creating your Git branch, name start your branch name with the [Tracker story's ID](https://www.pivotaltracker.com/help/articles/github_integration/#using-the-github-integration-branches).
5. When you are done developing the story and ready to push it up, open a [PR on GitHub](https://github.com/smartcontractkit/chainlink/pulls).
6. Mark your Tracker story as finished. Optionally, Tracker will automate this for you if you [include a tag in your commit message](https://www.pivotaltracker.com/help/articles/github_integration/#using-the-github-integration-commits).
7. When your PR has no outstanding problems raised, and has at least one approval, it can be merged. If the PR author has merge capabilities, they merge the PR themselves, if they don't the approver should merge for them.
8. Once the PR is merged, mark the Tracker story as delivered. This is the responsibility of whoever merged the PR.
9. The story will then go through acceptance testing.
10. If the Tracker story is marked as rejected, restart the process from step 4, creating a new branch.
11. If the story is accepted. Congratulations, and thank you for your contribution.


### New Acceptance Workflow:

1. [Pivotal] Check the top of the Backlog in [Tracker](https://www.pivotaltracker.com/n/projects/2129823).
2. [Pivotal] If the story has any Blockers listed, or someone else is listed as the Owner of the story, skip that story.
3. [Pivotal] Take the top story that you are capable of completing, and mark it as started.
4. [Local] When creating your Git branch, name start your branch name with the [Tracker story's ID](https://www.pivotaltracker.com/help/articles/github_integration/#using-the-github-integration-branches).
5. [Github] When you are done developing the story and ready to push it up, open a [PR on GitHub](https://github.com/smartcontractkit/chainlink/pulls).
6. [Pivotal] Mark the story as finished. Optionally, Tracker will automate this for you if you [include a tag in your commit message](https://www.pivotaltracker.com/help/articles/github_integration/#using-the-github-integration-commits).
7. [Github] When your PR has no outstanding problems raised, and has at least one approval, it can be tested for acceptance. (XXX: Need some way to clarify that they should not merge at this point, and an acceptance tester needs to be assigned to the PR)
8. [Pivotal] Mark the story as Delivered. This will let the person assigned for acceptance know that your story is ready for them to test.
9. [Github] If there are issues with your story from acceptance testing, they will let you know what they have found, and will request changes. If the story is accepted, the tester will merge the story for you.