Welcome to the EntityFramework6 wiki!

Reasons for typed DbIds:

1. This kind of check would be done at compile time:

System.Data.Entity.Core.MetadataException: 'Schema specified is not valid. Errors: 
Entities.EntityModel.csdl(2635,6) : error 0112: The types of all properties in the Dependent Role of a referential constraint must be the same as the corresponding property types in the Principal Role. The type of property 'X' on entity 'Y' does not match the type of property 'Id' on entity 'Z' in the referential constraint 'FK_Z_Y'.

Right now it's done at run time.
