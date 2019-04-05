# Perfmon4j Configuration Examples
## Thread Trace Configurations
A thread trace captures the code flow through monitors place throughout the system.  This will include any methods associated with classes and packages that were configured through instrumentation on the perfmon4j javaagent.

Thread traces can be output to the TextAppender or a SQLAppender.

### Basic Thread Trace

This example will capture a thread trace for all webrequest coming into the server with a path of "http://MYSERVER/examples/servlets"

```
<Perfmon4JConfig enabled='true'>`
  <appender name='myappender' className='org.perfmon4j.TextAppender'/>
  <threadTrace monitorName="WebRequest.examples.servlets" maxDepth="10">
    <appender name='myappender'/>
  </threadTrace>
</Perfmon4JConfig>
```
