This page is meant to collect notes that will eventually turn into a spec for next generation data storage within qcodes.

Below is Sanders dump of ideas.

Arguments to start design of new data store:
* Current QCoDeS database storage is slow and not optimized for storing large (multi-dimensional) arrays.
* Current QuTech core-tools database can only handle data stored as an n-dimensional array.
  It is also poorly designed and not space efficient.

Opportunities when designing a new data store:
* Enhance metadata and semantics for searching, presentation and interpretation of data
  - easy processing of similar data in store.
* Include proper data synchronization mechanisms to remote storage
  - especially the administration of synchronization is needed to know whether data has been synchronized and
    whether there have been changes since last sync. Some fingerprint or hashcode could be used, or some logging
    mechanism.
  - Synchronization could be "partitioned" to only update a part, e.g. metadata.

Future proof; ready for evolution:
* It should be possible to add features without breaking compatibility.
  - "Old" tools should still be able to read newer files, although they cannot use the new features.
  - New tools should be able to read older files.
* Include version and option specification in stored data.
* The data storage could already support/implement features that are not yet available when using QCoDeS Parameter.
* Data presentation and processing software could check for supported / unsupported features.

Requirements:
* Data format should be based on a well-known standard and readable with some known public tools.
* Writing data should be efficient without significant delays in the measurement.
* Reading data should also be efficient. 
  - Opening a dataset with 1e8 values (10 variables, dim: 100x100x1000 points, ~1 GB) should take less than several seconds.
* Reliable storage, also when measurement process is killed.
* Storage should support multiple data acquisition processes
* Storage format should allow efficient storage of n-dimensional arrays written in sequential order.
* Storage format should allow storage of "flat" data from a random sampled n-dimensional space.
* Storage format should have some flexibility in combining efficient sequential data and random sampling.
* Multiple data types should be properly supported, like float, complex, int64, int32, int8, bool
* Secondary axis should be supported.

Metadata:
* Structure of "flat" data should be specified (see Quantify). Is it a Grid, etc.?
  - every "axis"/setpoint could have a specification. There are many possibilities: TODO collect example for labs.
* Integer data can be labelled as bitset. (qubit register)
* Integer data can be labelled as enum with specification of enum mapping. Thus also store strings.
* Dimensions without coordinates can have attributes (name, label, unit) and a range specification.
  This is especially useful for a dimension that is a repetition of the measurement. 
  It is also useful for linear sweeps. It saves storage space, but also adds semantics.
  Note: right now about 1/3 of the data in the core-tools database is just repetitions of values from 0 to 999.
  About 1/2 of the data consists of linearly increasing setpoint values. 
  Probably less than 1/6 of all stored data is a non-trivial sequence.
* Implementation should provide an easy interface to write measurement data and to read measurement data.

To be discussed / Optional:
* Allow "partitioning" of dataset: raw and aggregated data stored in separate "files" to allow loading of only the aggregated data.
* Tooling to (automatically) convert the stored data without losing information, e.g. "flat" sequential array to n-D storage, 
  or Zarr to netcdf.

Semantics (metadata): For data presentation, processing, searching, filtering
* Standard list with quantity and unit names: rad, degrees, ... (Like standard for meteorological data)
* Qubit state awareness: raw sensor value, single shot qubit state, averaged qubit state.
* Qubit registers: qubit numbering, including ancilla qubits
* Qubit measurement: initialization, mid-circuit, readout, post-selection (mask)
* Charge state: raw sensor value
* Sensor scan: coulomb peaks, resonance frequency
* Qubit measurement types:
  - characterization: T1, T2, RB, Ramsey, Rabi, ...
  - calibration: ...
* Relations, dependencies between variables:
  - Measured variable that can be used on x-axis, e.g. Temperature.
* Relation to other datasets
* Grouping/Series, labelling/categories, 

Scenarios:
* Executing multi-qubit circuit with calibration steps on the fly. Store data with different dimensions.

Design hints (or why not use xarray):
* xarray uses dimensions and coordinates. 
* xarray can store scattered / streamed variable data with coordinates using 1 "dim".
* xarray can store n-D data in an efficient way avoiding duplication of coordinate values.
* xarray allows dimensions without coordinate values.
* ideally the design / implementation should consist of a measurement aware interface layer and a well defined storage layer.
  It should be possible to replace the storage layer by another implementation without impact on the interface layer.
  Multiple storage layers could be possible: network / web / rest API, file based, database, in memory, ...
* metadata could be stored in json format in a way that allows easy extension.
* metadata could be spread over multiple (xarray) attributes.

Implementation notes:
* xarray zarr storage allows writing of slices along 1 dimension. 
  When writing some dimensions will have to be "flattened".
* Backend formats to discuss: Database, hdf5, netcdf, zarr?
