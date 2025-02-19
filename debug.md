This guide explains the required steps to cut-off a productization branch for the next OpenShift Serverless Logic release and to prepare the Cekit descriptor files required to build the images.

# Tools

The following tools needs to be installed in your local system:

- Maven `3.9.6`
- Java `17`
- Node `20`
- pnpm `9.3.0`
- Go `1.21`

# Repositories info

1. kiegroup/drools
    1. Drools project is Java only build and is built on PNC.

2. kiegroup/kogito-runtimes
    1. Kogito-runtimes project is Java only build and is built on PNC.

3. kiegroup/kogito-app
    1. Kogito-apps project is Java only build and is built on PNC.

4. kiegroup/kogito-examples
    1. Kogito-examples project is Java only build and is built on PNC.

5. kiegroup/kie-tools
    1. Contains artifacts required by the images, like Quarkus DevUI. Builds are done on PNC.
        * *Notes*: This midstream repository has some poms that are specific to midstream and do not exist on Apache upstream, as upstream builds it in a totally different way.
    2. Contains the kn-workflow-plugin Binary and it is built on Brew as an RPM.

6. kubesmarts/osl-images
    1. Contains the Operator and Kn Workflow CLI images. Images build are done on OSBS.
        * *Notes*: Before OSL 1.36 the Operator and Kn Workflow CLI images were built from kiegroup/kogito-serverless-operator repository.
    2. Contains the offline maven repository for devmode and builder images. Builds are done on PNC.
        * *Notes*: Before OSL 1.36 the offline maven repositories were built from kiegroup/kogito-images repository.

7. kubesmarts/kie-tools
    1. Build all other images and Bundle image.
        * *Notes*: This is the new midstream fork of kiegroup/kie-tools and currently used to build images only. Before OSl 1.36 the Bundle image was built from kiegroup/kogito-serverless-operator repository.


# Productization cut-off

When it is decided to have a cut-off for a new OSL version, we first need to make sure that the `main` branches from midstream are in sync with `main` branches from Apache and then we can proceed with the cut-off.

# Cut-off for Java projects

For OSL 1.35 the branch name was `9.102.x-prod` and the version `9.102.0` which becomes `9.102.0.redhat-xxxxx` during productization builds.

For projects `kiegroup/drools`, `kiegroup/kogito-runtimes`, `kiegroup/kogito-app` and `kiegroup/kogito-examples` follow the steps:

1. Create a new branch from `main`, e.g: `9.102.x-prod`
2. Change the version from `999-SNAPSHOT` to the version of the release, e.g: `9.102.0`. Create a commit and push it to the prod branch.
    * Version change can be done using bash command like: `$ find . -name pom.xml | xargs sed -i "s/>999-SNAPSHOT</>9.102.0</g"`. See [push for Drools `9.102.x-prod` branch](https://github.com/kiegroup/drools/commit/099886f1d1e9afa2070a40d537b05c2428d0ebc6).
3. Remove modules not part of the product and adjust CI checks for prod branch.
    * To remove modules not part of the product run `$ ./productized/remove_modules.sh ./productized/modules` and create a commit with the changes.
    * To adjust CI checks for prod branch, you can see previous PR opened for those repositories. See [Drools PR for `9.102.x-prod branch`](https://github.com/kiegroup/drools/pull/85)
    * *Notes*: You can find those PRs for the other repos looking in PR merged on GitHub.

For project `kiegroup/kie-tools` follow the steps:

1. Create a new branch from `main`, e.g: `9.102.x-prod`
    * No other changes are required, as CI is currently not working properly for this repository and the versions from the poms will be replaced to correct versions during productization build due to PME tool usage.

# Cut-off for Images (kubesmarts/osl-images repository)

1. Create a new branch from `main`, e.g: `9.102.x-prod`
2. Change all versions references from previous release to current and open a PR with those changes.
    * Version change can be done using bash command like: `$ find . -name "*.yaml" | xargs sed -i "s/1.35/1.36/g"`, to change from 1.35 to 1.36 release.
3. After all changes are merged in kubesmarts/osl-images, including the version change, it is needed to update the cachito reference to the sha of commit on the top of the branch.
    * Edit file `osl-operator-image/logic-rhel8-operator-image.yaml` and change `ref` field inside `osbs` block. Push the changes to the prod branch.

There is no example PR yet for this repository as it was created after 1.35 and will be used first time for 1.36 release.

# Cut-off for Images (kubesmarts/kie-tools repository)


1. Create a new branch from `main`, e.g: `9.102.x-prod`
2. Update versions in index.js files
    1. Update variable `OSL__branchName` in `packages/redhat-env/env/index.js` with the proper branch name, e.g `1.35`
    2. Update variable `KIE_TOOLS_BUILD__streamName` in `packages/root-env/env/index.js` with proper stream version, e.g `1.35.0`
3. Bootstrap the root of kie-tools
    1. From the root of kie-tools, run `pnpm bootstrap`
4. Bootstrap each image that needs to be productized
    1. Run `pnpm bootstrap -r -F '@osl/osl-data-index-ephemeral-image...' -F '@osl/osl-data-index-postgresql-image...' -F '@osl/osl-jobs-service-ephemeral-image...' -F '@osl/osl-jobs-service-postgresql-image...' -F '@osl/osl-swf-builder-image...' -F '@osl/osl-swf-devmode-image...' -F '@osl/osl-management-console-image...'`

5. Build dependencies of `osl-management-console-image`
    1. Run `pnpm -r -F '@osl/osl-management-console-image...' build:dev`

6. Export productized version as env variables
    1. export KOGITO_RUNTIME_version=9.102.0.redhat-00004
       export SONATAFLOW_QUARKUS_DEVUI_VERSION=${KOGITO_RUNTIME_version}
       export QUARKUS_PLATFORM_GROUPID=com.redhat.quarkus.platform
       export QUARKUS_PLATFORM_version=3.8.6.SP1-redhat-00002



## Export versions and update generated folders

To avoid issues with productized version of Kogito and Drools, build the dependencies of `osl-management-console-image` before exporting the productized versions

```shell
pnpm -r -F '@osl/osl-management-console-image...' build:dev
```

Export productized versions as env variables

```shell
export KOGITO_RUNTIME_version=9.102.0.redhat-00004
export SONATAFLOW_QUARKUS_DEVUI_VERSION=${KOGITO_RUNTIME_version}
export QUARKUS_PLATFORM_GROUPID=com.redhat.quarkus.platform
export QUARKUS_PLATFORM_version=3.8.6.SP1-redhat-00002
```

Run `build:dev` for each image

```shell
pnpm -F '@osl/osl-data-index-ephemeral-image' -F '@osl/osl-data-index-postgresql-image' -F '@osl/osl-jobs-service-ephemeral-image' -F '@osl/osl-jobs-service-postgresql-image' -F '@osl/osl-swf-builder-image' -F '@osl/osl-swf-devmode-image' -F '@osl/osl-management-console-image' build:dev
```

## Commit changes and open PR

Last step is committing all changes done in the images that are going to be productized and open a PR to properly product branch.

To stage all required files, you can use:

```shell
git add packages/redhat-env/env/index.js packages/root-env/env/index.js packages/osl-*/generated
git add -f packages/osl-management-console-image/generated/modules/osl-management-console/added/image-env-to-json-standalone
git commit -m "update OSL images to version 1.35 CR1"
```

As a reference, take a look in the PR that was opened for OSL 1.35 CR1: https://github.com/kubesmarts/kie-tools/pull/23
