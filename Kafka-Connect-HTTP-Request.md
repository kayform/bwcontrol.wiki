|  |  |  |
|--------|--------|--------|
|GET|command|curl -i -X GET -H "Content-Type: application/json" http://K4M-KAFKA-1:8083/connectors/TV|
|        |URL|http://K4M-KAFKA-1:8083/connectors/TV|
|        |200|HTTP/1.1 200 OK</br>Date: Fri, 09 Sep 2016 03:27:42 GMT<br>Content-Type: application/json<br>Content-Length: 381<br>Server: Jetty(9.2.15.v20160210)</br>{""name"":""TV"",""config"":{""topics"":""TV.typetest,TV.typetest2,"",""hdfs.url"":""hdfs://K4M-BIGDATA-1:8020/user/hive/warehouse/test-postgres-jdbc-test2"",""tasks.max"":""3"",""flush.size"":""10000"",""connector.class"":""io.confluent.connect.hdfs.HdfsSinkConnector"",""rotate.interval.ms"":""60000"",""name"":""TV""},""tasks"":[{""connector"":""TV"",""task"":0},{""connector"":""TV"",""task"":1},{""connector"":""TV"",""task"":2}]}|
|        |404|HTTP/1.1 404 Not Found</br>Date: Fri, 09 Sep 2016 03:26:28 GMT</br>Content-Type: application/json</br>Content-Length: 56</br>Server: Jetty(9.2.15.v20160210)</br></br>{"error_code":404,"message":"Connector hdfsA not found"}|
|CREATE|command|curl -i -X POST -H "Content-Type: application/json" -d '{"name": "default-config","config": {"topics": "default-topic", "hdfs.url": "hdfs://K4M-BIGDATA-1:8020/user/hive/warehouse/test-postgres-jdbc-test2", "tasks.max": "3", "flush.size": "10000", "connector.class": "io.confluent.connect.hdfs.HdfsSinkConnector", "rotate.interval.ms": "60000"}}' http://K4M-KAFKA-1:8083/connectors/|
|        |URL|http://K4M-KAFKA-1:8083/connectors/|
|        |201|HTTP/1.1 201 Created</br> Date: Fri, 09 Sep 2016 03:30:13 GMT</br> Location: http://K4M-KAFKA-1:8083/connectors/hdfs-sinkYY</br> Content-Type: application/json</br> Content-Length: 165</br> Server: Jetty(9.2.15.v20160210)|
|        |409|HTTP/1.1 409 Conflict</br> Date: Fri, 09 Sep 2016 03:33:48 GMT</br> Content-Type: application/json</br> Content-Length: 70</br> Server: Jetty(9.2.15.v20160210)
|
|PUT|command|curl -i -X PUT -H "Content-Type: application/json" -d '{"flush.size":"10001","topics":"123","connector.class":"io.confluent.connect.hdfs.HdfsSinkConnector"}' http://K4M-KAFKA-1:8083/connectors/hdfs-sinkYY/config|
|        |URL|http://K4M-KAFKA-1:8083/connectors/hdfs-sinkYY/config|
|        |200|HTTP/1.1 200 OK</br> Date: Fri, 09 Sep 2016 03:34:24 GMT</br> Content-Type: application/json</br> Content-Length: 165</br> Server: Jetty(9.2.15.v20160210)</br></br> {""name"":""hdfs-sinkYY"",""config"":{""flush.size"":""10001"",""topics"":""123"",""connector.class"":""io.confluent.connect.hdfs.HdfsSinkConnector"",""name"":""hdfs-sinkYY""},""tasks"":[]}|
|        |command|curl -i -X PUT -H "Content-Type: application/json" -d '{"flush.size":"10001","topics":"123","connector.class":"io.confluent.connect.hdfs.HdfsSinkConnector"}' http://K4M-KAFKA-1:8083/connectors/TTT/config|
|        |URL|http://K4M-KAFKA-1:8083/connectors/TTT/config|
|        |201|HTTP/1.1 201 Created</br> Date: Fri, 09 Sep 2016 03:35:11 GMT</br> Location: http://K4M-KAFKA-1:8083/connectors/TTT</br> Content-Type: application/json</br> Content-Length: 149</br> Server: Jetty(9.2.15.v20160210)</br></br>{""name"":""TTT"",""config"":{""flush.size"":""10001"",""topics"":""123"",""connector.class"":""io.confluent.connect.hdfs.HdfsSinkConnector"",""name"":""TTT""},""tasks"":[]}|
|DELETE|command|curl -i -X DELETE -H "Content-Type: application/json" http://K4M-KAFKA-1:8083/connectors/hdfs-sinkYY|
|        |URL|curl -i -X DELETE -H "Content-Type: application/json" http://K4M-KAFKA-1:8083/connectors/hdfs-sinkYY|
|        |201|"HTTP/1.1 204 No Content</br>Date: Fri, 09 Sep 2016 03:47:23 GMT</br>Server: Jetty(9.2.15.v20160210)"|
|        |command|curl -i -X DELETE -H "Content-Type: application/json" http://K4M-KAFKA-1:8083/connectors/hdfs-sinkYY|
|        |URL|http://K4M-KAFKA-1:8083/connectors/hdfs-sinkYY|
|        |201|"HTTP/1.1 404 Not Found</br>Date: Fri, 09 Sep 2016 03:47:43 GMT</br>Content-Type:</br>application/json</br>Content-Length: 62</br>Server: Jetty(9.2.15.v20160210)</br></br>{""error_code"":404,""message"":""Connector hdfs-sinkYY not found""}"|