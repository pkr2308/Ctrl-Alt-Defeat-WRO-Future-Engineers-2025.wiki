Drive algorithms are implemented as classes, that inherit from the `IDriveAlgorithm` virtual class.
Drive algorithms take in a `VehicleData` struct, and return a `VehicleCommand` struct.

### Best practices
- Drive algorithms should be contained within their own class; they should not modify any other files.
- Drive algorithms should use drivers, instead of implementing interfaces on their own. This allows for easy changes/improvements to the hardware without rewriting anything other than the driver.
- Drive algorithms should use existing managers, drivers and utilities, rather than making new ones.