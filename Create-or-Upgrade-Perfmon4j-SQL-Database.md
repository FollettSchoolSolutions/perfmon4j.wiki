For the SQLAppender Perfmon4j uses [Liquibase](https://www.liquibase.org/) to maintain (creations/update) the tables in a SQL database.

This database has been tested on Microsoft SQL Server, however every effort has been made to make it generic and it should run on MySQL, Postgres, or any other database supported by Liquibase.

## To Create a Database 

* Create an empty database with a user that has create/update/delete schema access.
* Continue to the update steps

## To Update an Existing Database
* Run the perfmon4j-dbupgrader.jar executable jar using the specified command line.

java -jar .\lib\perfmon4j-dbupgrader.jar   driverJarFile=.\lib\sqljdbc4.jar  dri
verClass=com.microsoft.sqlserver.jdbc.SQLServerDriver  jdbcURL=jdbc:sqlserver://
localhost;DatabaseName=perfmon4j userName=perfmon4j  password=mypassword

