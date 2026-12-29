<!-- markdownlint-disable MD013 -->
<!-- markdownlint-disable MD024 -->

# Changelog

## [0.9.6](https://github.com/reanahub/reana-workflow-engine-yadage/compare/0.9.5...0.9.6) (2026-12-29)


### Build

* **python:** declare licence without deprecated classifier ([#316](https://github.com/reanahub/reana-workflow-engine-yadage/issues/316)) ([d947a85](https://github.com/reanahub/reana-workflow-engine-yadage/commit/d947a85a2557bd7793bc56403052c02f65209cbc))
* **python:** pin setuptools below 81 ([#296](https://github.com/reanahub/reana-workflow-engine-yadage/issues/296)) ([06acfb0](https://github.com/reanahub/reana-workflow-engine-yadage/commit/06acfb0ebd35571c8c239c92c007e54548e068ea))
* **python:** require Python 3.12 or later ([#320](https://github.com/reanahub/reana-workflow-engine-yadage/issues/320)) ([e01932c](https://github.com/reanahub/reana-workflow-engine-yadage/commit/e01932c7045f4530866e9a9d5a9d96b0741aacf5))
* **python:** upgrade to yadage 0.21.2 ([#312](https://github.com/reanahub/reana-workflow-engine-yadage/issues/312)) ([5d6d716](https://github.com/reanahub/reana-workflow-engine-yadage/commit/5d6d7165efb6a2bc3ffd14fcf78dc92fd4f68b6c))
* **python:** use jq 1.2.2 on aarch64/arm64 ([#282](https://github.com/reanahub/reana-workflow-engine-yadage/issues/282)) ([6221c47](https://github.com/reanahub/reana-workflow-engine-yadage/commit/6221c47ca769f186d0e82279f38b3792ba955e2f))
* **python:** use jq 1.2.2 on aarch64/arm64 ([#282](https://github.com/reanahub/reana-workflow-engine-yadage/issues/282)) ([0f02e74](https://github.com/reanahub/reana-workflow-engine-yadage/commit/0f02e7442e062215a3b02d6ac6dd41c47435f43a)), refs [#281](https://github.com/reanahub/reana-workflow-engine-yadage/issues/281)
* **python:** use Yadage pins from reana-commons ([#313](https://github.com/reanahub/reana-workflow-engine-yadage/issues/313)) ([1f04ebb](https://github.com/reanahub/reana-workflow-engine-yadage/commit/1f04ebb3e7075727b30acce158aea44acf56fd49))


### Features

* **externalbackend:** pass HTCondor CPU/memory/disk/requirements ([#303](https://github.com/reanahub/reana-workflow-engine-yadage/issues/303)) ([4e35a5e](https://github.com/reanahub/reana-workflow-engine-yadage/commit/4e35a5efbfe145c176516d1765b21c9db9f4e44a))
* **externalbackend:** pass K8s requests/limits to job controller ([#279](https://github.com/reanahub/reana-workflow-engine-yadage/issues/279)) ([6221c47](https://github.com/reanahub/reana-workflow-engine-yadage/commit/6221c47ca769f186d0e82279f38b3792ba955e2f))
* **externalbackend:** pass K8s requests/limits to job controller ([#279](https://github.com/reanahub/reana-workflow-engine-yadage/issues/279)) ([994ffa6](https://github.com/reanahub/reana-workflow-engine-yadage/commit/994ffa639c8b5f0dbe603f56cab30ffe863db3a4))


### Bug fixes

* **config:** use glob for egg-info in flake8 exclude ([#284](https://github.com/reanahub/reana-workflow-engine-yadage/issues/284)) ([51794e4](https://github.com/reanahub/reana-workflow-engine-yadage/commit/51794e4c467e2d3dcd57375ecac96f37d5de57c0))
* **externalbackend:** handle rejection without noisy traceback ([#301](https://github.com/reanahub/reana-workflow-engine-yadage/issues/301)) ([f283d95](https://github.com/reanahub/reana-workflow-engine-yadage/commit/f283d95a4681dbc692d9ba2ce69becd904a09bcd)), refs [#300](https://github.com/reanahub/reana-workflow-engine-yadage/issues/300)
* **git:** update .gitignore to exclude modules directory ([#302](https://github.com/reanahub/reana-workflow-engine-yadage/issues/302)) ([7dff82d](https://github.com/reanahub/reana-workflow-engine-yadage/commit/7dff82df0bfad3754ae8113dc681e40c6ce2ed4c))


### Code refactoring

* **pytest:** drop pytest-reana and use pytest directly ([#299](https://github.com/reanahub/reana-workflow-engine-yadage/issues/299)) ([5e735c1](https://github.com/reanahub/reana-workflow-engine-yadage/commit/5e735c1139ebec239b3271caeb6ddd60435fe95d))


### Code style

* **python:** adapt code base to the new black version ([#296](https://github.com/reanahub/reana-workflow-engine-yadage/issues/296)) ([cdfc12c](https://github.com/reanahub/reana-workflow-engine-yadage/commit/cdfc12c51083e160d5ad493012440296f4f45b8a))


### Continuous integration

* **actions:** upgrade GitHub actions to latest versions ([#318](https://github.com/reanahub/reana-workflow-engine-yadage/issues/318)) ([b2b8c52](https://github.com/reanahub/reana-workflow-engine-yadage/commit/b2b8c5277555b2bbb4d09cab9d44c021009f56d6))
* **commitlint:** fix local running of commit linter on macOS ([#286](https://github.com/reanahub/reana-workflow-engine-yadage/issues/286)) ([4d2fd09](https://github.com/reanahub/reana-workflow-engine-yadage/commit/4d2fd091f4ffb53d401530eec5a43814e2be413e))
* **docker:** remove unused image release job ([#317](https://github.com/reanahub/reana-workflow-engine-yadage/issues/317)) ([e96a639](https://github.com/reanahub/reana-workflow-engine-yadage/commit/e96a63932012339bf7dbc3c45072a180ce8fd04d))
* **jsonlint:** add JSON linting ([#288](https://github.com/reanahub/reana-workflow-engine-yadage/issues/288)) ([e04c7fa](https://github.com/reanahub/reana-workflow-engine-yadage/commit/e04c7fabcbce987dc10883f92112ad1a7702ec2f))
* **markdownlint:** add Markdown linting ([#288](https://github.com/reanahub/reana-workflow-engine-yadage/issues/288)) ([2dd9310](https://github.com/reanahub/reana-workflow-engine-yadage/commit/2dd9310028d82d4aae366212f8fa1ab6692a9b17))
* **markdownlint:** less permissive global configuration ([#297](https://github.com/reanahub/reana-workflow-engine-yadage/issues/297)) ([58687fd](https://github.com/reanahub/reana-workflow-engine-yadage/commit/58687fd6eaf3562aabf35c4e8acba4ac749be4fe))
* **prettier:** add Prettier code formatting checks ([#288](https://github.com/reanahub/reana-workflow-engine-yadage/issues/288)) ([49e092d](https://github.com/reanahub/reana-workflow-engine-yadage/commit/49e092d5cdb9b7a1c5127cd67e8e038dffbbde69))
* **release-please:** upgrade action to v5 ([#309](https://github.com/reanahub/reana-workflow-engine-yadage/issues/309)) ([0684337](https://github.com/reanahub/reana-workflow-engine-yadage/commit/06843374f75243e93c845f7fb40da2983f891c96))
* **run-tests:** add usage help and refactor options ([#297](https://github.com/reanahub/reana-workflow-engine-yadage/issues/297)) ([3161193](https://github.com/reanahub/reana-workflow-engine-yadage/commit/316119311767d25b675d990661839113fa3e78c4))
* **run-tests:** use clear headings and highlight errors ([#319](https://github.com/reanahub/reana-workflow-engine-yadage/issues/319)) ([537add7](https://github.com/reanahub/reana-workflow-engine-yadage/commit/537add7e19f473bf7634cffde568e7b58fe23fea))
* **runners:** upgrade CI runners to Ubuntu 22.04 ([#282](https://github.com/reanahub/reana-workflow-engine-yadage/issues/282)) ([6221c47](https://github.com/reanahub/reana-workflow-engine-yadage/commit/6221c47ca769f186d0e82279f38b3792ba955e2f))
* **runners:** upgrade CI runners to Ubuntu 22.04 ([#282](https://github.com/reanahub/reana-workflow-engine-yadage/issues/282)) ([029019e](https://github.com/reanahub/reana-workflow-engine-yadage/commit/029019e01343ac39bdadf1c6df347dd2199bcfa3))
* **shfmt:** add shell script formatting checks ([#288](https://github.com/reanahub/reana-workflow-engine-yadage/issues/288)) ([93fee91](https://github.com/reanahub/reana-workflow-engine-yadage/commit/93fee912cdc860c28ff69fe2b46deaef5441791f))
* **yamllint:** add YAML linting ([#288](https://github.com/reanahub/reana-workflow-engine-yadage/issues/288)) ([c9a5399](https://github.com/reanahub/reana-workflow-engine-yadage/commit/c9a5399327d6f64aeb27c67efaa42600fa563176))

## [0.9.5](https://github.com/reanahub/reana-workflow-engine-yadage/compare/0.9.4...0.9.5) (2024-11-29)

### Build

* **docker:** pin setuptools 70 ([#274](https://github.com/reanahub/reana-workflow-engine-yadage/issues/274)) ([bc505d8](https://github.com/reanahub/reana-workflow-engine-yadage/commit/bc505d84a4092610e883e766ad08d2efefe8d908))
* **python:** bump shared REANA packages as of 2024-11-28 ([#276](https://github.com/reanahub/reana-workflow-engine-yadage/issues/276)) ([5911143](https://github.com/reanahub/reana-workflow-engine-yadage/commit/59111432c2c5a7fea98a71ffb2d78a9e7c1a47af))

### Features

* **externalbackend:** allow Compute4PUNCH backend options ([#269](https://github.com/reanahub/reana-workflow-engine-yadage/issues/269)) ([1ce8e6a](https://github.com/reanahub/reana-workflow-engine-yadage/commit/1ce8e6a41f14996c50c53fcd7e84565626756ace))

## [0.9.4](https://github.com/reanahub/reana-workflow-engine-yadage/compare/0.9.3...0.9.4) (2024-03-04)

### Build

* **docker:** install correct extras of reana-commons submodule ([#256](https://github.com/reanahub/reana-workflow-engine-yadage/issues/256)) ([8b4caf0](https://github.com/reanahub/reana-workflow-engine-yadage/commit/8b4caf033a765d2db77942a94a58807ac2230ca7))
* **docker:** non-editable submodules in "latest" mode ([#249](https://github.com/reanahub/reana-workflow-engine-yadage/issues/249)) ([a57716a](https://github.com/reanahub/reana-workflow-engine-yadage/commit/a57716a5d7ca6c453f3ed6b977226e47139a9ead))
* **python:** bump all required packages as of 2024-03-04 ([#261](https://github.com/reanahub/reana-workflow-engine-yadage/issues/261)) ([2a02e19](https://github.com/reanahub/reana-workflow-engine-yadage/commit/2a02e19bbf1a3c8b29f8185e4946d382aa8f27e5))
* **python:** bump shared REANA packages as of 2024-03-04 ([#261](https://github.com/reanahub/reana-workflow-engine-yadage/issues/261)) ([493aee1](https://github.com/reanahub/reana-workflow-engine-yadage/commit/493aee14c1224d5d961c792cc12d21bff314b007))

### Bug fixes

* **progress:** correctly handle running and stopped jobs ([#258](https://github.com/reanahub/reana-workflow-engine-yadage/issues/258)) ([56ef6a4](https://github.com/reanahub/reana-workflow-engine-yadage/commit/56ef6a4e434d82d8cfb9916bcfa84a0219bc2e03))

### Code refactoring

* **docs:** move from reST to Markdown ([#259](https://github.com/reanahub/reana-workflow-engine-yadage/issues/259)) ([37f05e6](https://github.com/reanahub/reana-workflow-engine-yadage/commit/37f05e6f864c33b721f7926f60d6f68f9d2f841a))

### Continuous integration

* **commitlint:** addition of commit message linter ([#251](https://github.com/reanahub/reana-workflow-engine-yadage/issues/251)) ([f180e21](https://github.com/reanahub/reana-workflow-engine-yadage/commit/f180e211438df74e23b5f538710d08afb92ae6b2))
* **commitlint:** allow release commit style ([#262](https://github.com/reanahub/reana-workflow-engine-yadage/issues/262)) ([1b8b6b8](https://github.com/reanahub/reana-workflow-engine-yadage/commit/1b8b6b87782c4ea006d6bd5ca5b3f2e1bb721287))
* **commitlint:** check for the presence of concrete PR number ([#257](https://github.com/reanahub/reana-workflow-engine-yadage/issues/257)) ([9ddb488](https://github.com/reanahub/reana-workflow-engine-yadage/commit/9ddb4885fbc008c25394adde08dd94411217f5fe))
* **release-please:** initial configuration ([#251](https://github.com/reanahub/reana-workflow-engine-yadage/issues/251)) ([dc4fa7a](https://github.com/reanahub/reana-workflow-engine-yadage/commit/dc4fa7a741af36b1fc1968eba18a98597ace26c9))
* **release-please:** update version in Dockerfile ([#254](https://github.com/reanahub/reana-workflow-engine-yadage/issues/254)) ([8f18751](https://github.com/reanahub/reana-workflow-engine-yadage/commit/8f18751696f0ebbf5c0d08b08d9c3e58ee3e3897))
* **shellcheck:** fix exit code propagation ([#257](https://github.com/reanahub/reana-workflow-engine-yadage/issues/257)) ([8831d9e](https://github.com/reanahub/reana-workflow-engine-yadage/commit/8831d9e319545889b6e4ce1a589e140bb2fa2275))

### Documentation

* **authors:** complete list of contributors ([#260](https://github.com/reanahub/reana-workflow-engine-yadage/issues/260)) ([68f97a0](https://github.com/reanahub/reana-workflow-engine-yadage/commit/68f97a0aff07b16e2707423185925c8d6d22c33b))

## 0.9.3 (2023-12-14)

* Changes `jq` dependency version on amd64 architecture to older version, making certain Yadage workflows much faster.

## 0.9.2 (2023-12-12)

* Adds automated multi-platform container image building for amd64 and arm64 architectures.
* Adds metadata labels to Dockerfile.
* Fixes container image building on the arm64 architecture.

## 0.9.1 (2023-09-27)

* Fixes container image names to be Podman-compatible.

## 0.9.0 (2023-01-19)

* Adds support for specifying `slurm_partition` and `slurm_time` for Slurm compute backend jobs.
* Adds support for Kerberos authentication for workflow orchestration.
* Adds support for Rucio authentication for workflow jobs.
* Changes the base image of the component to Ubuntu 20.04 LTS and reduces final Docker image size by removing build-time dependencies.

## 0.8.2 (2022-02-08)

* Changes dependencies to solve compatibility issues with `Yadage 0.20.2` version.

## 0.8.1 (2022-02-07)

* Adds support for specifying `kubernetes_job_timeout` for Kubernetes compute backend jobs.
* Fixes workflow stuck in pending status due to early Yadage fail.

## 0.8.0 (2021-11-22)

* Adds users quota accounting.
* Changes workflow specification loading to be done in `reana-commons`.
* Changes workflow engine to reduce the number of API calls to REANA-Job-Controller.
* Changes workflow engine to remove duplicated messages to the job status message queue.

## 0.7.5 (2021-07-05)

* Changes internal dependencies to remove click.

## 0.7.4 (2021-04-28)

* Adds support for specifying `kubernetes_memory_limit` for Kubernetes compute backend jobs.

## 0.7.3 (2021-03-17)

* Changes workflow engine instantiation to use central REANA-Commons factory.
* Changes job command strings by removing interpreter when possible and using central REANA-Commons job command serialisation.

## 0.7.2 (2021-02-03)

* Fixes minor code warnings.
* Changes CI system to include Python flake8 and Dockerfile hadolint checkers.

## 0.7.1 (2020-11-10)

* Adds support for specifying `htcondor_max_runtime` and `htcondor_accounting_group` for HTCondor compute backend jobs.
* Fixes restarting of Yadage workflows.

## 0.7.0 (2020-10-20)

* Adds creation of workflow visualisation graph by default when a workflow runs.
* Adds option to specify unpacked Docker images as workflow step requirement.
* Adds handling of workflow specification load logic that was done before in `reana-client`.
* Adds support for VOMS proxy as a new authentication method.
* Adds support for `initfiles` operational option.
* Adds pinning of all Python dependencies allowing to easily rebuild component images at later times.
* Changes Yadage workflow engine to version 0.20.1.
* Changes base image to use Python 3.8.
* Changes code formatting to respect `black` coding style.
* Changes documentation to single-page layout.

## 0.6.1 (2020-05-25)

* Upgrades REANA-Commons package using latest Kubernetes Python client version.

## 0.6.0 (2019-12-20)

* Allows to specify compute backend (HTCondor, Kubernetes or Slurm) and
  Kerberos authentication requirement for Yadage workflow jobs.
* Upgrades Python to 3.6.
* Upgrades Yadage to 0.20.0.
* Upgrades Packtivity to 0.14.21.
* Sets default umask 002 for jobs writing to the workflow workspace.
* Allows setting UID for the job container runtime user.
* Moves workflow engine to the same Kubernetes pod with the REANA-Job-Controller
  (sidecar pattern).

## 0.5.0 (2019-04-23)

* Makes workflow engine independent of Celery so that independent workflow
  instances are created on demand for each user.
* Centralises the initialisation of `WorkflowStatusPublisher`.
* Introduces CVMFS mounts in job specifications.
* Makes docker image slimmer by using `python:2.7-slim`.
* Centralises log level and log format configuration.

## 0.4.0 (2018-11-06)

* Improves AMQP re-connection handling. Switches from `pika` to `kombu`.
* Utilises common openapi client for communication with REANA-Job-Controller.
* Changes license to MIT.

## 0.3.1 (2018-09-07)

* Pins REANA-Commons and Celery dependencies.

## 0.3.0 (2018-08-10)

* Tracks workflow progress.

## 0.2.0 (2018-04-19)

* Upgrades Yadage workflow ecosystem versions (Yadage 0.13, Packtivity 0.10).
* Adds logs to the workflow models in the database.

## 0.1.0 (2018-01-30)

* Initial public release.
