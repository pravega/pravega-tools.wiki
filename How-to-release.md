# Major Release

Here we describe the steps to create a major release. Note that **most of these steps are focused on the Pravega CLI tool submodule, which is the only one that is a Gradle project** (the rest are just scripts). Let's assume that the version we want to release is `x.y.0`.

1. Tag the current commit point of the `master` branch:
```
git checkout master
git tag branch-x.y
git push origin branch-x.y
```

2. Create an issue to update `master` branch Pravega artifact to the release version for Pravega CLI. At the moment, the artifacts version in `gradle.properties` should be of the form `x.y.0-abc-SNAPSHOT`. This issue should describe the need to change the artifacts to its release form `x.y.0`.

3. Create a PR addressing the previous issue by updating the `gradle.properties` file as:
```
pravegaCliVersion=x.y.0
pravegaVersion=x.y.0
```

4. Once the previous PR has been merged, we need to create a release branch and tagging it as follows:
```
git pull
git checkout -b rx.y
git push origin rx.y
git checkout rx.y
git tag vx.y.0
git push origin vx.y.0
```

5. Create release candidate on GitHub. On the GitHub repository page, go to releases and create a new draft. Fill out the recently created tag `vx.y.0` and then fill the title and short release notes.

6. Publish the release candidate from GitHub. Once this is all done, publish the release candidate by clicking on the button on the draft page.

7. Create a new issue to update `master` branch to the artifacts for the new major version to come in Pravega CLI.

8. Create a PR to address the previous issue. This PR should at least update `gradle.properties` of Pravega CLI as follows:
```
pravegaCliVersion=x.(y+1).0-SNAPSHOT
pravegaVersion=x.(y+1).0-abc-SNAPSHOT
```
