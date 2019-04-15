I don't really like the fact the EF6 needs to keep and use the EDMX file. I believe there are technical ways to create and run the ORM without it.

EF 6 is using the edmx at design and runtime for multiple reasons. At least a few of them can be outsourced to the code files, which has some advantages.

1. Checking the type of the Foreign key columns. If this would be done at compile time, you wouldn't need to run the app in order to detect inconsistencies.
2. Naming of the related entities in Foreign key relationship. At one of my previous jobs (where we were using Linq2Sql), I have used the name of the Foreign keys to extract the names of the related entities. Having a naming standard for the FKs made it easy and intuitive to have the related entities names in code.