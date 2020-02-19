# Release Process

To release a new version of the library, just create a [new release](https://github.com/dump247/javapoet-dsl/releases) in github with a new version number. Creating the release starts the [publish release github workflow](https://github.com/dump247/javapoet-dsl/blob/master/.github/workflows/publish.yml) automatically.  If successful, the publish workflow will release the new version to maven central.

Note: the [build](https://github.com/dump247/javapoet-dsl/blob/master/.github/workflows/build.yml) github workflow will automatically create a draft release when a change is merged to master.

## If the release fails

* Check there are no existing staging repositories in nexus. If a previous release failed and the staging repository still exists, this will cause future releases to fail until the repository is removed.