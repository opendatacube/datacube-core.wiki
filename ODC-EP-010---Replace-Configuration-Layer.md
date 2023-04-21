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

### Design Concerns

#### Single file vs multiple/merged config files

A multi-file implementation provides some desirable features for large centrally managed installation, e.g. NCI and (to a lesser extent) sandbox, however it can lead to confusion about where the current configuration is actually coming from, and makes the interaction between configuration from config files and configuration from environment variables more complex and confusing.

Given the confusing and complex nature of the current implementation is a driving force behind this EP, a single file solution is preferred. Large centrally managed installations should advise users to make a copy the default configuration file and modify it, rather than creating a new configuration file that is read in conjunction with the default file.

#### Config file format

The current Windows INI style config format only supports a single layer of hierarchy, which places limits on what other (i.e. non-index-layer-specific) configuration can be added to the configuration layer.

Given the existing heavy use of YAML in ODC, a switch to a YAML-based configuration file format is worth considering.

#### Interaction Between Environment Variables and Config Files.

Configuration via environment variables is essential in e.g. cloud-deployed environments where leaking of credentials is a serious risk, and is therefore a required feature.

The existing interaction is quite complex and unexpected. E.g. environment variables are not used at all if a config file is explicitly specified, but are merged on top default config files.  

I am currently leaning towards an implementation where environment variables are always read when set, overriding values in configuration files.  E.g. it would be possible to have configuration files deployed providing most configuration, only injecting the password with an environment variable.



## Feedback


## Voting

## Enhancement Proposal Team
* Paul Haesler (@SpacemanPaul)

## Links

