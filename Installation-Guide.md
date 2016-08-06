## Prerequisites

* Java 6 SDK
* [GlassFish v2.1.1](https://glassfish.java.net/downloads/v2.1.1-final.html)
* LDAP server for user authentication. If you don’t already have an LDAP server (e.g. Active Directory or OpenLDAP) you can use [OpenDS](https://opends.java.net/).
* Web server for serving assets
* MySQL server for storing data
* (Optional) Mail server for sending e-mail

## Installing Glassfish

1. Download and install Glassfish v2.1.2 from http://glassfish.java.net/downloads/v2.1.1-final.html (installation directory will be referred to as %GLASSFISH_HOME%)
2. After installation start the GlassFish server

```
GLASSFISH_HOME/bin/asadmin start-domain domain1
```

### Set-up the Security Realm (User Authentication)

* Replace `LDAP_DIRECTORY` with the URL to your LDAP directory
* Replace `BASE_DN` with the Base DN of your LDAP directory
* Replace `GROUP_BASE_DN` with the DN of your user groups in the LDAP directory

```
asadmin create-auth-realm --classname com.sun.enterprise.security.auth.realm.ldap.LDAPRealm --property "directory=LDAP_DIRECTORY:base-dn=BASE_DN,dc\=com:group-base-dn=GROUP_BASE_DN:jaas-context=ldapRealm" Converge
```

Example

```
asadmin create-auth-realm --classname com.sun.enterprise.security.auth.realm.ldap.LDAPRealm --property "directory=ldap\://localhost\:389:base-dn=ou\=people,dc\=dev,dc\=getconverge,dc\=com:group-base-dn=ou\=groups,dc\=dev,dc\=getconverge,dc\=com:jaas-context=ldapRealm" Converge
```

### JDBC Connection Pool

* Replace `USERNAME` with the username required to access the MySQL database
* Replace `PASSWORD` with the password required to access the MySQL database
* Replace `DATABASE_NAME` with the name of the database created for Converge
* Replace `SERVER_NAME` with the server name where the database exists
* Replace `SERVER_PORT` with the port of the database server 

```
asadmin create-jdbc-connection-pool --datasourceclassname com.mysql.jdbc.jdbc2.optional.MysqlDataSource --restype javax.sql.DataSource --property user=USERNAME:password=PASSWORD:databaseName=DATABASE_NAME:serverName=SERVER_NAME:portNumber=SERVER_PORT ConvergePool
```

Example

```
asadmin create-jdbc-connection-pool --datasourceclassname com.mysql.jdbc.jdbc2.optional.MysqlDataSource --restype javax.sql.DataSource --property user=converge:password=converge:databaseName=converge:serverName=localhost:portNumber=3306 ConvergePool
```

### JDBC Resource

```
asadmin create-jdbc-resource --connectionpoolid ConvergePool jdbc/converge
```

### JavaMail Resource

```
asadmin create-javamail-resource --mailhost=localhost --mailuser=converge --fromaddress=noreply@getconverge.com mail/converge
```

### JMS Resources

```
asadmin create-jms-resource --restype javax.jms.QueueConnectionFactory jms/connectionFactory
asadmin create-jms-resource --restype javax.jms.Queue --property Name=editionServiceQueue jms/editionServiceQueue
asadmin create-jms-resource --restype javax.jms.Queue --property Name=newswireServiceQueue jms/newswireServiceQueue
asadmin create-jms-resource --restype javax.jms.Queue --property Name=catalogueHookQueue jms/catalogueHookQueue
asadmin create-jms-resource --restype javax.jms.Queue --property Name=outletServiceQueue jms/outletServiceQueue
```

### JVM Options

```
asadmin create-jvm-options -Dsolr.solr.home=/opt/glassfish/domains/domain1/solr/home
asadmin create-jvm-options -Dsolr.solr.data=/opt/glassfish/domains/domain1/solr/data
asadmin create-jvm-options "-XX\:MaxPermSize=500m"
```

### HTTP Service - Enable SSO between Web Applications
```
asadmin set server-config.http-service.virtual-server.server.property.sso-enabled="true"
```

### Restart GlassFish

```
GLASSFISH_HOME/bin/asadmin stop-domain domain1
GLASSFISH_HOME/bin/asadmin start-domain domain1
```

## Installing Converge

1. Create a home (working) directory for Converge, e.g. `/home/converge/converge` (referred to from here as `%CONVERGE_HOME%`)
2. Copy the contents of [`src/main/resources/solr`](https://github.com/getconverge/converge-1.x/tree/master/src/main/resources) to `%CONVERGE_HOME%/solr/`
3. Deploy Solr on Glassfish by copying [apache-solr.1.4.1.war](apache-solr-1.4.1.war) to `%GLASSFISH_HOME%/domains/domain1/autodeploy`
4. Execute the [Converge database script](https://github.com/getconverge/converge-1.x/blob/master/src/main/resources/sql/converge_baseline.sql) on the converge database
4. Deploy Converge by getting a copy of the latest `converge.ear` version from http://mvn.getconverge.com/dk/i2m/converge/converge-ear/ to `%GLASSFISH_HOME%/domains/domain1/autodeploy`

 