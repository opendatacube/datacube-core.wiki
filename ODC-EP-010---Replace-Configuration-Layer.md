# ODC-EP 10 - Replace configuration layer

## Overview

A ground-up, compatibility-breaking rewrite of the configuration layer.

### Proposed By

Paul Haesler (@SpacemanPaul)

### State

* [x] In draft
* [ ] Under Discussion
* [ ] In Progress
* [ ] Completed
* [ ] Rejected
* [ ] Deferred

### Motivation

The existing configuration layer is complex, inconsistent and poorly documented. Further details on the behaviour in 1.8.x can be found in [Issue #1258](https://github.com/opendatacube/datacube-core/issues/1258).  Any effort to fully and accurately document the existing behaviour would likely result in confusing and unreadable documentation.

1.9 (or 2.0) is a good opportunity to retire accumulated technical debt and replace the existing code with something more consistent and maintainable without being weighed down by backwards compatibility.

### Configuration features/quirks in v1.8.x

1. Configuration file using Python standard `configparser` library - Windows "ini" style format.
2. Configuration file can contain:
- A special "user" section specifying a default environment.
- A named section per available environment, each environment contains information specifying which index driver to use and any required connection and authentication information required to connect to the relevant database backend.
3. Capacity to merge environments from multiple configuration files.  (Inconsistently exposed. Available through the CLI but not directly through the Datacube() constructor.)
4. Default config search path and environments are defined if user supplies neither.  Exact fall-back rules are convoluted.
5. Can inject config directly with environment variables.  This behaviour is poorly documented and interacts inconsistently and/or unexpectedly with 3 and 4 above and some configuration items are not configurable with environment variables (in particular selecting an index driver other than the default).
6. `$DATACUBE_CONFIG_PATH` environment variable allows setting a single file location which sits at a fixed place in search path.
7. Configuration layer is **only** used for configuring the index driver.  Other ODC configuration (e.g. AWS/S3/rasterio config, etc.) is handled separately.

## Proposal


## Feedback


## Voting

## Enhancement Proposal Team
* Paul Haesler (@SpacemanPaul)

## Links

