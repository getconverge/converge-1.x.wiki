Below is a list of commands to execute to set-up a vanilla Ubuntu 14.04 server to serve Converge.

## Utilities

```
sudo apt-get install unzip
```

## Java

```
sudo add-apt-repository ppa:webupd8team/java
sudo apt-get update
sudo apt-get install oracle-java6-installer
```

## MySQL

```
sudo apt-get install mysql-server
```

Pick a password for the root user and note it down as the `MYSQL_ROOT_PASSWORD`.


## Apache

```
sudo apt-get install apache2
a2enmod proxy
a2enmod proxy_http
```

## GlassFish

If the below version doesn't work for your operating system, you can find another version on this page: https://glassfish.java.net/downloads/v2.1.1-final.html

```
wget http://download.java.net/javaee5/v2.1.1_branch/promoted/Linux/glassfish-installer-v2.1.1-b31g-linux.jar
java -Xmx256m -jar glassfish-installer-v2.1.1-b31g-linux.jar
```
Accept the License agreement
```
sudo mv glassfish /opt/
cd /opt/glassfish
sudo chmod -R +x lib/ant/bin
sudo lib/ant/bin/ant -f setup.xml
```

## MySQL JDBC

```
wget http://dev.mysql.com/get/Downloads/Connector-J/mysql-connector-java-5.1.30.tar.gz
tar zxvf mysql-connector-java-5.1.30.tar.gz -C /tmp
sudo cp /tmp/mysql-connector-java-5.1.30/mysql-connector-java-5.1.30-bin.jar /opt/glassfish/domains/domain1/lib/
```

## OpenDS

```
wget http://java.net/downloads/opends/promoted-builds/2.2.1/OpenDS-2.2.1.zip
sudo unzip ~/OpenDS-2.2.1.zip -d /opt
sudo /opt/OpenDS-2.2.1/setup
Server? cn=Directory Manager
Please provide the password to use for the initial root user: secret
Please re-enter the password for confirmation: secret
LDAP clients? 389
Administrator Connector to accept connections? 4444
Base DN? dc=dev,dc=getconverge,dc=com
Options for populating the database: 1) Only create the base entry
Do you want to enable SSL? no
Do you want to enable Start TLS? no
Do you want to start the server when the configuration is completed? yes
What would you like to do? 1) Setup the server with the parameters above
```

## What's next?

[Next step you must configure the installed software.](Initial Configuration)
