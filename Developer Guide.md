The purpose of the Developer Guide is to communicate the tools, conventions and methodologies used for development of Converge.

## Getting Started as a Developer

Contributing to Converge requires experience developing applications using Java Standard Edition v1.6, Java Enterprise Edition v5 and Maven v3. The most complicated of the three is the Java Enterprise Edition (JEE5). The frontend of Converge is written in JavaServer Faces v1.2 with the Rich Faces v3.3.3 framework. The majority of the business logic is implemented using Enterprise JavaBeans (EJB) v3. The majority of the EJBs are stateless beans implemented with local interfaces. There are also a handful of message-driven beans (MDBs) using the Java Messaging Service (JMS). Data persistence is as Entity Beans using the Java Persistence API (JPA). JPA is configured to work with MySQL but may also work with other relational databases with JDBC drivers available. Security is implemented through Security Realms implemented on the application server. On top of standard security a layer of custom security is also implemented in Converge. The custom security layer is implemented using an LDAP-complaint directory (such as Microsoft Active Directory or OpenDS). Converge plug-ins are implemented using plain Java.

### Software Prerequisites

- Java 7 SDK must be installed on your system
- Maven 3 must be installed on your system
- GlassFish v2.1.1 must be installed on your system

### Step 1: Checking out the code

Converge aspires to follow Continuous Delivery practices. That means that you will always find the latest and most stable code in the master branch.

`git clone https://github.com/getconverge/converge-1.x.git`

This will give you a clone of the master branch of converge-1.x from Github.

The cloned directory will be referred to as `CONVERGE_HOME`

### Step 2: Building the code

Converge uses Maven as its build system. Once the code has been checked out you can build the code by executing the command below.

```
cd CONVERGE_HOME
mvn clean install
```

### Step 3: Configuration

Before deploying Converge, you must configure GlassFish. See the DevOps section.

### Step 4: Deployment

Converge is deployed by copying the `converge.ear` file from the converge-ear project to the `autodeploy` folder in the GlassFish installation:

```
cd CONVERGE_HOME
cp modules/converge-ear/target/converge.ear GLASSFISH_HOME/domains/domain1/autodeploy
```

## Version Control

Converge is versioned in a Git repository hosted by GitHub: https://github.com/getconverge/converge-1.x

We strive for the principle of [Continuous Delivery](https://en.wikipedia.org/wiki/Continuous_delivery) thereby always having releasable code in the master branch and avoiding feature branches. To achieve Continuous Delivery we use developing patterns such as [Feature Toggle](http://martinfowler.com/bliki/FeatureToggle.html) and [Branch by Abstraction](http://martinfowler.com/bliki/BranchByAbstraction.html). All commits must be atomic and never break the master branch. To achieve Continuous Delivery the majority of the code base must be covered by automated unit and/or acceptance tests.
The master branch is integrated by the Converge [Jenkins server](http://ci.getconverge.com/) upon every commit to the Git repository.

## Related Links

- [Code Convention](Code Convention)
