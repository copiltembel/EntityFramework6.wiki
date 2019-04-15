EF6 does not support 1-1 relationships where the PKid is not the same. 

Consider the following comparison between an SSMS diagram and the extracted model in EF6 edmx:

![SSMS Diagram](https://github.com/copiltembel/EntityFramework6/blob/master/Ssms.PNG)

![Edmx Diagram](https://github.com/copiltembel/EntityFramework6/blob/master/Edmx.PNG)

There are 2 groups of tables that have the same relationships (1-0..1). SSMS correctly identifies both of them as being 1-0..1 relationships. Edmx does not.

