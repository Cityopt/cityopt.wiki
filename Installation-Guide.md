CITYOPT Tool Development Environment installation guide
-------------------------------------------------------

The CITYOPT Tool is implemented in Java 8 and built using Maven.  The user 
interface runs on the Apache Tomcat web server. To install the development
environment follow these steps:

1. Install Java 8 SDK

2. Install Tomcat 7.0 (https://tomcat.apache.org/download-70.cgi)
    - Add attribute maxPostSize="100000000" to connector elements in Tomcal 7.0/conf/server.xml
    - Increase max-file-size to 52428800 and max-request-size to 52428800 in Tomcat 7.0\webapps\manager\WEB-INF\web.xml

3. Install TortoiseSVN (http://www.tortoisesvn.net)

4. Install Eclipse for EE developers (http://www.eclipse.org/)
	(Alternatives: Instead of Eclipse Luna, Eclipse Kepler can also be used, but it
	requires Java 8 patches.  If starting from non-EE Eclipse, you'll need to
	install the Maven plugin m2e and its Java 8 patches.)

5. Install following Eclipse extension packages (Help menu -> Eclipse marketplace):
    - Collaboration -> Subversive SVN Team provider (version control tool)
    - Tomcat: development environment for Tomcat web server
    - JBoss Tools: web and database development tools (Hibernate)
    - Spring Tool Suite

6. Install Lombok (http://projectlombok.org/download.html)
    - Open a console window (with administrator privileges if Eclipse is installed 
    in a restricted directory like C:\Program Files). 
    - Change directory to your local maven repository, where maven should have downloaded the lombok java archive:
    e.g. `C:\Users\Olli\.m2\repository\org\projectlombok\lombok\1.14.8`.
    - Run the lombok.jar using `java -jar lombok-1.14.8.jar`, select Eclipse 
    installation folder and restart Eclipse.
	
7. Install PostgreSQL 9.4 database server
    [http://www.enterprisedb.com/products-services-training/pgdownload]

8. Install PostGIS 2.1 extension
    [http://postgis.net/windows_downloads]

    From the PostgreSQL Stack Builder tool:
    - pgJDBC (Java database driver for PostgreSQL)

    The user interface uses a database called `CityOPT` and JUnit tests use a
    database called `CityOptEmptyTestDb`.  Instructions for setting up the
    database are in web-client/sql/readme.txt

9. Install Apros (http://www.apros.fi) 
    (or similar simulation software, see user guide simulation chapter)
    - Get Apros license (http://www.apros.fi/en/contact)
	
    To run Apros simulations, you need an Apros simulation server profile, which
    is essentially a batch version of Apros.  By default the Apros simulation
    server profile should be installed in `C:\Apros\profiles`.

    Currently we use the `Apros-Combustion-5.13.06-64bit` profile.

    You also need a valid Apros license which is activated using the VTT license
    key manager.

    The Apros simulation server expects to find gzip.exe on the system path.  If
    you don't have it already (e.g. from cygwin), then please install gzip from
    [http://gnuwin32.sourceforge.net/packages/gzip.htm]

10. Checkout the code
    - If you want to use the tool and make changes locally checkout the code
    in SVN and start working with the main branch: 
    https://github.com/Cityopt/cityopt
    - If you would like to develop the tool, checkout the code with Git and create 
    a new branch for it. When you are finished with your code changes make a pull 
    request for merging the code to the main branch. In that case use Git for 
    checking the code out and in: 
    https://github.com/Cityopt/cityopt

11. Create Eclipse workspace and import existing maven top level project cityopt-planning

12. Install simulation client library
	- In Eclipse go to cityopt-planning -> cityopt-target -> Install simulation client library.launch (right click run as -> Install simulation client library)


Server installation
-------------------

Cityopt Tool can be run either locally or it can be deployed to a server as a WAR file.
If a server is used, it needs the following installations before the tool can be run succesfully:

1. Install Java 8 SDK

2. Install Tomcat 7.0 (https://tomcat.apache.org/download-70.cgi)
    - Add attribute maxPostSize="100000000" to connector elements in Tomcal 7.0/conf/server.xml
    - Increase max-file-size to 52428800 and max-request-size to 52428800 in Tomcat 7.0\webapps\manager\WEB-INF\web.xml

3. Install PostgreSQL 9.4 database server
    [http://www.enterprisedb.com/products-services-training/pgdownload]

4. Install PostGIS 2.1 extension
    [http://postgis.net/windows_downloads]

    From the PostgreSQL Stack Builder tool:
    - pgJDBC (Java database driver for PostgreSQL)

    The user interface uses a database called `CityOPT` and JUnit tests use a
    database called `CityOptEmptyTestDb`.  
 
    - Create database tables (Instructions for setting up the
    database are in web-client/sql/readme.txt)

5. Install Apros (http://www.apros.fi) (or similar simulation software, see manual)
    - Get Apros license (http://www.apros.fi/en/contact)
	
    To run Apros simulations, you need an Apros simulation server profile, which
    is essentially a batch version of Apros.  By default the Apros simulation
    server profile should be installed in `C:\Apros\profiles`.

    Currently we use the `Apros-Combustion-5.13.06-64bit` profile.

    You also need a valid Apros license which is activated using the VTT license
    key manager.

    The Apros simulation server expects to find gzip.exe on the system path.  If
    you don't have it already (e.g. from cygwin), then please install gzip from
    [http://gnuwin32.sourceforge.net/packages/gzip.htm]


Repository contents
-------------------

The repository contains the following Eclipse projects:

- web-client - user interface and database access.

- sim-eval - generic simulation layer, evaluation of expressions.

- opt-ga - genetic algorithm based optimization.

- cityopt-target - Apros simulation server client library.

- sim-runner - simple command line interface for the Apros simulation server
  client library for manual testing.  Not needed for the CityOPT Tool.

- opt-runner - integrates the Opt4J graphical user interface with CityOPT
  modules.  Can be used for testing Opt4J algorithms with Apros models.
  Not needed for the CityOPT tool.

- test-resources - test data shared between multiple subprojects.
  Not needed for the production version of the CityOPT tool.

- misc - miscellaneous; e.g. an Apros script required in CityOPT.

In addition, the top-level Maven build file pom.xml is directly in the trunk
folder.


Build process
-------------

The project is built using [Apache Maven], which is included in Eclipse
for Java EE developers.

In brief: build dependencies are declared in the pom.xml files in each project
subfolder, and common dependencies are declared in the pom.xml file in the
top-level folder.  The Eclipse Maven plugin constructs the Eclipse project
files from the Maven pom.xml files.

At times you will need to select Maven > Update project from the project
context menu in the Eclipse Package Explorer window.  Other than that, Eclipse
builds the software mostly automatically, and downloads required open source
libraries from public Maven repositories.

HOWEVER: Due to technical issues the Apros simulation server client
library has to be installed manually in the local Maven repository on your
workstation.  See cityopt-target/README.md for instructions.

Running tests
-------------

To run unit tests for the web-client, sim-eval and opt-ga packages:
- *Run As > JUnit Test* e.g. at the project level

To test the user interface manually:
- *Run As > Run on Server* for the web-client project

TomCat Deployment
-----------------

The general tomcat deployment details (url) are part of the pom.xml in web-client.
The required tomcat credentials are stored in maven settings - a sample settings.xml is provided.

Windows:	C:\Users\UserName\\.m2\settings.xml

Deployment to the server
------------------------

Cityopt tool can be run locally in Eclipse and Tomcat plugin or remotely in a server. The remote server 
needs Tomcat and Apros (if used) installations. Also the database PostgreSQL has to be installed and
the database tables created. After this Cityopt tool can be deployed as a WAR file:

1. Build WAR file in Eclipse
    - Open cityopt-planning project
    - Right click "Build complete.launch" and select run as build complete
2. Copy the WAR file to the server
3. PostgreSQL database update
    - Open pgAdmin III in the server
    - Run the latest SQL database script (if changed) for both CityOPT and EmptyTestDb databases
4. Tomcat manager in server
    - Open Tomcat manager in browser
    - Deploy the WAR file