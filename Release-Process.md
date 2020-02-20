To release a new version of the library, just create a [new release](https://github.com/dump247/javapoet-dsl/releases) in github with a new version number. Creating the release starts the [publish workflows](https://github.com/dump247/javapoet-dsl/blob/master/.github/workflows/) in the [project actions](https://github.com/dump247/javapoet-dsl/actions) automatically.  If successful, the publish workflows will release the new version to maven central and github packages.

There are two publishing workflows defined: one for maven central and one for github actions. They can be restarted independently if they fail.

The [build](https://github.com/dump247/javapoet-dsl/blob/master/.github/workflows/build.yml) github workflow will automatically create a draft release when a change is merged to master. This draft release can be used to kick of the release process.

## Maven Release Issues

`WrongNumberOfRepositories was thrown with message 'Wrong number of received repositories in state 'open'. Expected 1, received X'. Giving up. Configure longer timeout if necessary.`

This error occurs when there are more than one staging repository in nexus when the release runs. Drop the existing staging repositories in oss.sonatype.org and restart the release workflow. Dropping repositories can take a few minutes, so wait for it to complete.