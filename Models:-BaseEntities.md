BaseEntities are structures made of an EntityID, an EntityType and SpatialRepresentation. While the ID and the Type can be directly translated between java objects and the FOM structure, SpatialRepresentation needed to be adapted. While the FOM file describes a "VariantStruct", the java adaptation uses a SpatialRepresentation interface class with two possible implementations: SpatialRVStruct and SpatialFPStruct. 

In normal TestSuite execution, BaseEntities can typically be created in two ways: from receiving bytes through an HLA federation and decoding them into a BaseEntity object or by creating one through the BaseEntity CSVReader.

When these Objects are published and sent on an HLA Federation, they typically stay for the entirety of the simulation (unless destroyed by a detonation). Decoding a Base Entity is done by subscribing to its ObjectClassHandle and then requesting the Attribute Values to then be decoded into the BaseEntity java object.
