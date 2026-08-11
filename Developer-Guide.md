This page is meant to provide a guideline for developing the **IONOS Cloud Crossplane Provider**, a guideline in sync with decisions took inside the SDKs & Tooling Team regarding this product. :1st_place_medal:

_New proposals are always welcomed in order to improve the Crossplane Provider!_

# Integration of a new service

## Step 1 - Define API

In order to add a new service into the Crossplane Provider, you have to define the CRDs in sync with the IONOS API. When adding a new service, you will use a group for that service. A group can contain multiple versions and multiple CRDs.

### Define Group
The `apis` directory contains multiple groups defined.
- [ ] create a new directory into the `apis` folder with the name of the new service - at this point, you can use abbreviations (e.g.: `compute`)
- [ ] inside the new directory `<service-name>`, a directory named after the CRD's version should be included (e.g.: `v1alpha1`)
- [ ] inside the new directory `<version-name>`, a file `groupversion_info.go` should be present. This file contains `+groupName`, `+versionName` and those should be updated accordingly with the new service name. Update also the constants defined.

### Define Resource
The `<version-name>` directory can contain multiple resources defined. A new resource is defined in a `<resource-name>_types.go` file.
- [ ] create a `<resource-name>_types.go` file, which is used for the definition of a new resource
- [ ] update `<resource-name>Parameters` struct in sync with the API, and the properties the user can set. This struct represents the interaction between the user and the IONOS API. It is recommended to add validations for the fields in sync with the API: required, minimum, maximum, supported values, multiple of, etc. See more validations [here](https://book.kubebuilder.io/reference/markers/crd-validation.html).
- [ ] update `<resource-name>Observation` struct with fields that are set by the API, but not by the user (e.g.: state, resource ID)
- [ ] _note_: before the `<resource-name>` struct, comments for `+kubebuilder` should be present. Using `printcolumn`, you define which columns to be printed using `kubectl` command for the resource defined, and which what priority. If the priority is 1, the column will be printed using `-o wide` option from `kubectl`.
- [ ] _note_: make sure the variables `<resource-name>Kind`, `<resource-name>GroupVersionKind` are also updated

### Reference a Resource
A resource can be referenced in the Crossplane Provider IONOS Cloud, in order to solve dependencies between resources.
- [ ] add `<resource-name>Config` struct into the `<resource-name>_types.go` file. Define `reference:type` and `reference:extractor` in the `+kubebuilder:` comments. For the extractor, implement a function named `Extract<resource-name>Id` into a `references.go` file - which extracts the resource id which is the external name of the CR.
- [ ] _note_: a resource from another group can be referenced. Use `github.com/ionos-cloud/crossplane-provider-ionoscloud/apis/<group-name>` in the comments.

### Generate CRDs
If you install crossplane for the first time:
- [ ] `make submodules` in order to import/update the common build scripts.

After defining the resources for the new service, you can generate the resources.
- [ ] into the `apis/apis.go` file, add to schema the new type of resource defined in the previous steps
- [ ] `make generate` in order to generate files like `.deepcopy.go` and `package/crds/` where the new resources are defined
- [ ] `make crds.clean` in order to clean up the `package/crds` generated files
 
## Step 2 - Define Clients
In order for the Crossplane Provider controllers to interact with the IONOS SDKs and finally, with the APIs, clients need to be defined.
When integrating a new service:
- [ ] create a new directory under the `internal/clients` directory, with the `<service-name>` (e.g. `compute`)
- [ ] for each resource, create a new directory under `internal/clients/<service-name>`, named after the `<resource-name>` (e.g. `datacenter`)
- [ ] into the `<resource-name>.go` file, wrap methods from the SDKs for the resources in order to use them in Crossplane Provider Controllers. Define methods for generating input from CR for create, for update. Add method for `LateInitializer()` if necessary - if properties that can be set and updated by the user, are set by the API, if no value is set. Add method for checking if the resource is up to date - the `Is<resource-name>UpToDate()` function is called in every reconcile loop, and it must be defined by the developer.
- [ ] _note_: when adding a new IONOS SDK Go, the new configuration for it will be set in `internal/clients/ionoscloud.go`

## Step 3 - Define Controllers
Crossplane Provider uses Managed Resources and Controllers in order to manage infrastructure in IONOS Cloud directly from Kubernetes.
Controllers are maintained into the `internal/controller` directory.
- [ ] create a similar structure with the `clients` one. Create `<service-name>/<resource-name>` directory.
- [ ] in the `Setup()` function, options set by the user in `cmd/provider/main.go` are set in the controller. Options like poll interval, creation grace period, with initializers can be set
- [ ] in the `Connect()` function, new clients are produced, clients declared in the `external<resource-name>` struct. Since resources are dependent, multiple clients can be used at this point (to get features of a datacenter, IPs, etc.)
- [ ] the `Observe()` function is called at every reconciliation loop. It gets the resource from the API and it checks if the resource is up to date. It updates state, if necessary. If used, `LateInitializer()` is also called at this point. 
- [ ] the `Create()`, `Update()`, `Delete()` functions are used to manage CRUD operations on IONOS Cloud Resource
- [ ] finally, the controller `Setup()` is added into the `internal/controller/ionoscloud.go`.

## Step 4 - Test
In order to test the new service added:
- [ ] add e2e integration tests into the `cluster/local` into a new script called `integration_tests_<service-name>.sh`
- [ ] include the new tests into the `integration_tests.sh` script - you can add an option if the new tests should be run. Consider setting that option into the `.github/workflows/ci-daily.yaml`
- [ ] use `make -j2 build VERSION=latest` to create docker images with the latest updates
- [ ] use `make e2e VERSION=latest` to run the e2e tests

## Step 5 - Documentation

### Examples
Add examples for the new service:
- [ ] in the `examples/ionoscloud` directory, create a new `<service-name>` directory
- [ ] in the `examples/ionoscloud/<service-name>` directory, add specification YAML files for each new resource: `<resource-name>.yaml` (exception: `cluster.yaml` should better be called `k8s-cluster.yaml`)

### Documentation
Add documentation for the new service:
- [ ] in the `tools/doc/main.go` define the entire name of the service into the `servicesAbbrevDirectoriesMap` collection (e.g.: `"compute": "compute-engine"`). The documentation for the resources from that service will be generated into the `docs/apis/<entire-service-name>` directory.
- [ ] in the `tools/doc/main.go` define any exceptions for example files, exceptions from the format: `<resource-name>.yaml`, to be able to correctly identify the examples
- [ ] use `make docs.update` for generating the new files (_note_: the old documentation may be updated, you can `git checkout` that or add it)
- [ ] it is recommended to check the generated files, to make sure the examples are correct and the content is valid
- [ ] update `docs/summary.md` file with the new service.

Done with the integration of a new service into Crossplane Provider for IONOS Cloud. 🎉

# Release a new version

In order to release a new version of Crossplane Provider, a new tag will be created.
- [ ] from the terminal, make sure you have the `master` branch up to date. Use `git pull`
- [ ] _note_: it is recommended to update the `docs/CHANGELOG.md` file with the new version and merge it (optional step if the documentation is already updated)
- [ ] it is recommended to use the following commit message when updating `docs/CHANGELOG.md` file: "doc: update version MAJOR.MINOR.PATCH" to be able to track the commit history and see when the release was created and what has been changed since
- [ ] from the terminal, create a new tag using `git tag` command. (e.g.: `git tag -a "vMAJOR.MINOR.PATCH" -m "Crossplane Provider IONOS Cloud version MAJOR.MINOR.PATCH"`
- [ ] push the new tag: `git push origin vMAJOR.MINOR.PATCH`
- [ ] start the CD workflow against the new tag: `gh workflow run cd.yml --ref vMAJOR.MINOR.PATCH` (or, in the GitHub UI, _Actions_ > _CD_ > _Run workflow_, selecting the tag). This will result in new docker images of crossplane-provider-ionoscloud [here](https://github.com/orgs/ionos-cloud/packages?repo_name=crossplane-provider-ionoscloud)
- [ ] _note_: CD is dispatch-only since [#375](https://github.com/ionos-cloud/crossplane-provider-ionoscloud/pull/375) - pushing the tag by itself does **not** start it. The optional `skip-checks` input skips the e2e tests and the trivy/govulncheck scans; leave it unchecked for a normal release
- [ ] after the CD workflow is successfully done, create a new release from the new tag, adding the corresponding release notes

Done with the release of a new version of Crossplane Provider for IONOS Cloud. 🎉

# Using submodules

In order to import the submodule used for make targets, use:

```bash
make submodules
```

And it will be integrated according with the definition from `.gitmodules` file.

# Tests

Crossplane Provider for IONOS Cloud has **e2e integration tests,** which **create resources** on IONOS Cloud. The tests create an k8s cluster, install crossplane and crossplane provider ionoscloud and CRs resources. Crossplane Provider will create resources on IONOS Cloud accordingly with the specification files.

The tests can be run _per service_, by setting specific env variables. By default, in the CI for every PR, commit on master, only compute tests will run. All the tests are performed during daily workflow, which runs in every working day of the week. After the tests for a service are performed, the resources created are cleaned up, and afterwards, the next service is considered.

## Test account

The test account used for crossplane provider tests is **`ionosctl-v5@cloud.ionos.com`** (despite its name, this test account is used only for crossplane provider testing). 

# General Recommendations

- [ ] "format" go imports aligned with best practices, using `goimports -l -w` before merging (you can use `sudo apt install golang-golang-x-tools` for installation of the tool)
- [ ] use `feat/fix/doc/test` as prefix for new commits and for names in PRs - this helps keeping a clean history of the commits and on the updates when releasing a new version of the tool;
- [ ] for PRs, use `squash and merge` option - this helps keeping a clean history of the commits;
- [ ] for PRs, try to make a PR for a change, not adding multiple changes to the same PR - this helps keeping a transparent history of the updates to the users and other developers as well;
- [ ] make sure to follow SonarCloud recommendations when possible;
- [ ] consistency over the code base and documents is highly encouraged.
 
Happy Developing! 🎉
