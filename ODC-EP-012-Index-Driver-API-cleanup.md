
## Overview

This EP is a proposal for a cleanup and rationalisation of the Index Driver API (i.e. the API that a new index driver is required to implement).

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

The index driver API has evolved organically over time, mostly in an environment where there was only one index driver implementing it. 

Now that there are multiple index drivers (and vague plans for more), the technical debt accrued during this ad hoc growth and evolution is starting to present unnecessary obstacles to both the development of future index drivers and the maintenance of existing drivers.

The aim of this EP is to simplify and minimise the effort required to implement a new index driver, and to allow the codebases for existing index driver to be cleaned up and simplified.

Wherever possible, new methods will be introduced and old methods deprecated in 1.9.x releases, with deprecated methods removed in 2.0.x releases.  Backwards compatibility between 1.8.x and 1.9.x releases will be preserved where possible (apart from deprecation warnings).

### Proposal

#### 1. AbstractIndexDriver

In 1.8, `AbstractIndexDriver` defines two abstract methods: 

* `connect_to_index`:  Simply calls `from_config()` from the driver's AbstractIndex implementation.
* `metadata_type_from_doc`: Builds an unpersisted MetadataType model from an MDT document (i.e. a dictionary).  Essentially a duplicate of the `from_doc()` method on the Metadata Resource (see below).

Proposal:

* `index_class`:  New abstract method, returns the driver's AbstractIndex implementation.  (1.9)
* `connect_to_index`: no longer abstract.  Calls `self.index_class().from_config(...)` directly (1.9)
* `metadata_type_from_doc`:  Deprecate in 1.9, remove in 2.0

#### 2. AbstractIndex

##### 2a. Boolean "supports" flags

`AbstractIndex` defines a set of boolean flags which implementations can override to specify which parts of the API they support. The basic concept seems sound, but the exact list of flags could do with a cleanup:

In 1.8:

* `supports_persistence` (default: True)


