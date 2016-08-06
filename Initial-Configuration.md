This page describes how to initially configure a provisioned environment.

## Glassfish Configuration

To enter these configurations make sure that GlassFish is running, e.g.  `./asadmin start-domain domain1`

### Security Realm

```
asadmin create-auth-realm --classname com.sun.enterprise.security.auth.realm.ldap.LDAPRealm --property "directory=ldap\://localhost\:389:base-dn=ou\=people,dc\=dev,dc\=getconverge,dc\=com:group-base-dn=ou\=groups,dc\=dev,dc\=getconverge,dc\=com:jaas-context=ldapRealm" Converge
```

### JDBC Connection Pool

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
