### Introduction
McNative provides a global database registry for all McNative based plugins. This page describes how to configure 
storage systems in the storage.yml in the McNative folder.

### Index
* [Driver configuration](#driver-configuration)
    * [H2 Portable](#h2-portable)
    * [MySQL / MariaDB](#mysql--mariadb)
* [Database configuration](#database-configuration)
* [Complete MySQL example ](#complete-mysql-example)

***

### Driver configuration

In this section you define database drivers for McNative plugins. You can use one driver for different plugins 
to save performance. See in the examples below the available drivers.

Support for PostgreSql, MS-SQL and MongoDB is already planned.

**Example**

#### H2 Portable
H2 is a local database like SqlLite. H2 is very fast and can be used if you have a simple single spigot server 
without the ability to use a remote database. 

```
drivers: 
  default: 
    location: 'plugins\McNative\databases'
    driver: 'net.pretronic.databasequery.sql.driver.SQLDatabaseDriver'
    name: 'Default'
    dialectName: 'H2Portable'
```

#### MySQL, MariaDB, PostgreSQL, MsSQL
We recommend for all servers and networks to use a remote sql database. The following example shows 
how to use a mysql database, we also support MariaDB, PostgreSQL and MsSQL.

If you are running MariaDB use `MariaDB` as `dialectName`. <br />
If you are running PostgreSQL use `PostgreSQL` as `dialectName`. <br />
If you are running MsSQL use `MsSQL` as `dialectName`. <br />
```
drivers: 
  default: 
    address: '127.0.0.1:3306'
    username: 'McNative'
    password: 'masked'
    driver: 'net.pretronic.databasequery.sql.driver.SQLDatabaseDriver'
    name: 'MySQL'
    dialectName: 'MySQL'
```



#### MongoDB
MongoDB is another alternative to use with McNative, but we always recommend using a relational database such as MariaDB or PostgreSQL, as all plugins are designed for this type of database and offer better performance for this use case. Also, use MongoDB only if you are experienced in it.

```
drivers: 
  default: 
    driver: 'net.pretronic.databasequery.mongodb.driver.MongoDBDatabaseDriver'
    name: 'MongoDB'
    connectionString: 'YOUR MONGODB STRING'
    username: 'root'
    password: 'masked'
```

***

### Database configuration
You have to configure for each plugin one or more database (It depends on the plugin). Every database is 
assigned to a plugin. Use default as `name` if the plugin does not describe more about databases or use the 
name which is defined by the author of the plugin. The option `database` is the name of the database from your storage system. 
The `driverName` is the driver which is configured above.
 
**Example**
```
databases: 
  - pluginName: 'DKCoins'
    name: 'default'
    database: 'Minecraft_DKCoins'
    driverName: 'default'
```

### Complete MySQL example 
```
drivers: 
  default: 
    address: '127.0.0.1:3306'
    username: 'McNative'
    password: 'masked'
    driver: 'net.pretronic.databasequery.sql.driver.SQLDatabaseDriver'
    name: 'MySQL'
    dialectName: 'MySQL'
databases: 
  - pluginName: 'McNative'
    name: 'default'
    database: 'McNative'
    driverName: 'default'
  - pluginName: 'DKCoins'
    name: 'default'
    database: 'DKPlugins'
    driverName: 'default'
  - pluginName: 'DKperms'
    name: 'default'
    database: 'DKPlugins'
    driverName: 'default'
```
