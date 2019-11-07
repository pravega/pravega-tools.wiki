# Preparing the branch

## Major Release

Here we describe the steps to create a major release. Let's assume that the version we want to release is `x.y.0`.

1. Tag the current commit point of the `master` branch:
```
git checkout master
git tag branch-x.y
git push origin branch-x.y
```

2. Create an issue to update `master` branch Pravega artifact to the release version. At the moment, the artifacts version in `gradle.properties` should be of the form `x.y.0-abc-SNAPSHOT`. This issue should describe the need to change the artifacts to its release form `x.y.0`.

3. Create a PR addressing the previous issue by updating the `gradle.properties` file as:
```
pravegaVersion=x.y.0
```



