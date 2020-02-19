To release a new version of the library, just create a [new release](https://github.com/dump247/javapoet-dsl/releases) in github with a new version number. Creating the release starts the [publish workflows](https://github.com/dump247/javapoet-dsl/blob/master/.github/workflows/) in the [project actions](https://github.com/dump247/javapoet-dsl/actions) automatically.  If successful, the publish workflows will release the new version to maven central and github packages.

There are two publishing workflows defined: one for maven central and one for github actions. They can be restarted independently if they fail.

The [build](https://github.com/dump247/javapoet-dsl/blob/master/.github/workflows/build.yml) github workflow will automatically create a draft release when a change is merged to master. This draft release can be used to kick of the release process.

## If the release fails

* For maven central, check there are no existing staging repositories in nexus. If a previous release failed and the staging repository still exists, this will cause future releases to fail until the repository is removed. Drop the existing staging repositories and restart the publish workflow.
