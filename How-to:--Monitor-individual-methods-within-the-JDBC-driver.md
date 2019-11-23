When you specify –eSQL flag on the perfmon4j java agent command line you can monitor individual method calls on any class that implements the one or more of these JDBC interfaces:
* java.sql.CallableStatement
* java.sql.Connection
* java.sql.Driver
* java.sql.PreparedStatement
* java.sql.ResultSet
* java.sql.Statement

For example if you the Microsoft JDBC driver and wanted to know how often this method was called:
* com.microsoft.sqlserver.jdbc.SQLServerStatement.processExecuteResults()

You could add the following to your perfmonconfig.xml:
`<monitor name='SQL. processExecuteResults '>
     <appender name='PUT YOUR APPENDER NAME HERE' pattern="."/>  
</monitor>`

**Note:** Monitoring is grouped by method name, only.  Package and class name is not used. This means every method with the same name, of every class within a JDBC driver, is captured under the same monitor name.

For example consider the following close methods on 2 classes that are part of the JDBC driver:
* com.microsoft.sqlserver.jdbc.SQLServerStatement.close()
* com.microsoft.sqlserver.jdbc.SQLServerPreparedStatement.close()

If you monitored ‘SQL.close’ you would get combined counts for invocations across both of these methods (along with any other close methods on any JDBC classes).
