# ODC Index layer overview

Work is now underway, lead by to overhaul the ODC index layer to support Enhancement Proposals:

- [ODC-EP02 Support for multiple databases](ODC-EP-002---Support-for-multiple-DC-databases)
- [ODC-EP03 Replace the ODC Index and Internal Database API](ODC-EP-003---Replace-the-ODC-Index-and-Internal-Database-API)
- [ODC-EP04 Use alternative Index Backends](ODC-EP-004---Use-alternative-index-backends)

## Work Plan and Current Status:

- [x] Separate index driver API definition from the implementation of the default index driver (DONE: #1226)
- [x] Modularise default index driver into a separate Python sub-package (DONE: #1231)
- [x] Implement "null" index driver - an index driver that presents an always-empty index. (Validates driver abstraction layer, potentially useful for ODC use-cases that do not make use of the index. (DONE: #1236)
- [x] Implement an "in-memory" index driver that presents a fully-functional but transient index that runs purely in memory and does not persist beyond the lifetime of the Datacube instance. (UNDERWAY)
- [ ] Rework and refinement of the index driver API to support new features, as discussed in [ODC-EP03](ODC-EP-003---Replace-the-ODC-Index-and-Internal-Database-API).  Aim would be to maintain 100% backwards compatibility of the default drive, with the in-memory driver being the test-bed for validating approaches and determining how much backwards compatibility will be possible with future persistent index drivers.  Ideally the in memory driver will fully support both the legacy API and the future enhanced API. Once full simultaneous compatiblity of both APIs becomes impossible, a configuration option would allow switching between the two APIs once full compatibility becomes impossible.
- [ ] Development of a new geotemporal search-optimised index driver based on PostGIS.
- [ ] Bless the new PostGIS driver as default index driver and relegate the old PostGres driver as a legacy driver.  (ODC v2.0.0 release)

This is presented as a linear progression of tasks, but in the real world, there will be regular revisiting and refinement of earlier steps as work progresses.

## SUPERCEDED

This plan has been superceded by the more detailed [ODCv2 Road Map](ODC-v2-Roadmap)