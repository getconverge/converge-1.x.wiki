## Database Conventions

MySQL is the backend database used for the application. Follow the conventions below when working with MySQL.

### Engine and charset

The storage engine should always be MyISAM and the database and table character sets should always be UTF8.

### Database

Databases must be named using the project code (`converge`). If more than one database is required prefix the name with `converge_` followed by a purposeful name. Create databases using the following command:
`CREATE DATABASE converge DEFAULT CHARSET UTF8;`

### Tables

All tables must be UTF8 encoded. table name should be lowercase with underscore used for separation of words. The name of the table should be singular noun. Create tables using the following command:
`CREATE TABLE user_account;`

### Versioning

Table alterations should be stored in a file with the name of the database followed by the version of the database to upgrade, the target version, an optional text about the upgrade and finally `sql` as the extension. The version number follows the semantic versioning scheme `major_version.minor_version.revision_version`, e.g. `converge_3.0.0_3.0.1_added_index.sql`

The initial file is named `converge_baseline.sql`

All versions should be saved in the same directory (`/src/main/resources/setup/mysql`). It must be possible to execute the files sequentially to upgrade to a new version.


## Java Conventions

### Code Convention

The [Oracle Java Code Convention](http://www.oracle.com/technetwork/java/codeconv-138413.html) must be followed in structuring the Java code.

### Embedded Documentation Convention

Embedded documentation must follow the [Oracle JavaDoc Convention](http://www.oracle.com/technetwork/java/javase/documentation/index-137868.html).


## Logging Conventions

### Support Logging

Support logging is used by support staff, system administrators and operators to diagnose a failure or monitor the progress of a running system. Support logging levels are `SEVERE`, `WARNING`, `INFO` and `CONFIG`.

### Diagnostic Logging

Diagnostic logging is used by developers to trace and debug issues. Diagnostic logging should not be enabled in production environments. Diagnostic logging levels are `FINE`, `FINER`, and `FINEST`.

As a rule of thumb stack traces should always be logged at the `FINEST` level.
