## 1. Database
### RDBMS
For runtime state persistence MDW 6 uses a relational database (MySQL, MariaDB or Oracle), just like MDW 5.5.  However, document storage has been externalized in MDW 6 and so a data conversion step is needed for in-flight workflow continuation.  Execute this upgrade script to update the data model and migrate document data: [blob/master/mdw/database/mysql/upgrade_from_mdw55.sql](blob/master/mdw/database/mysql/upgrade_from_mdw55.sql).

### MongoDB
A key advantage of MDW 6 is the option to use a special-purpose document store instead of the old RDBMS CLOB technique.  In the absence of any MongoDB configuration in mdw.properties, MDW will store document values as CLOBS in the column DOCUMENT_CONTENT.CONTENT.  This is convenient in situations like local development where you may not wish to install MongoDB.  If you have MongoDB, you can set `mdw.mongodb.host` and `mdw.mongodb.port`, to tell MDW to use this 