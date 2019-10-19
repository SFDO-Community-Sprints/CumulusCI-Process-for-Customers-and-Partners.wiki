## Why should I use CumulusCI & GitHub over Point & Click Packaging?

### ComulusCI & GitHub

* **Master Branch** - Using the correct path with ComulusCI & Github allows for the Master Branch to always be ready to cut for release

* **Release Management** - Updates to both managed and unmanaged packages can be released to all connected orgs

* **Automated Release Notes** - _github_release_notes_ - Generates release notes by parsing pull request bodies of all merged requests between two tags, _github_release_report_ - Parses various GitHub release notes to various info

* **Version Control** - Becuase items can be held in GitHub if/when there is an issue with a release you are able to roll it back to what it was before the release while you work out the bugs.
 
* There is also a question about the **folder format**, with CumulusCI there are two commands that help with this: _dx_convert_from_ - Converts force-app directory in sfdx format into metadata format under src, _dx_convert_to_ - Converts src directory metadata format into sfdx format under force-app.

* **Robot Framework** - This framework uses Python to create automated tasks the run against both the API and UI for testing purposes. For more information scroll to "Why Robot over Manual Testing"


## Why Robot over Manual Testing

* **Setup & Teardown steps** - Automation for creating and deleting test records

* **Testing** - All automated tests are run through both the REST API and the UI

* **Waiting** - Waiting is automatically handled within the testing scripts

* **Regression Testing** - The ability to create an edge case test in a .robot file. Withing the edge file you can keep all edge cases for later updates to ensure all edge cases pass any updates. (See Robot Framework Tutorial)




