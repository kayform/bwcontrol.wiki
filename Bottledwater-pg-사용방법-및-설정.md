<body>
<a name="Bottledwater-pg-사용방법-및-설정"></a>
<h1 >Bottledwater-pg 사용방법 및 설정<a href="#Bottledwater-pg-사용방법-및-설정" class="wiki-anchor">&para;</a></h1>


<h2>KAFKA 기동방법<br /><pre>
K4M-KAFKA-1 서버로 root유저 접속

cd /bigdata/confluent
./bin/zookeeper-server-start etc/kafka/zookeeper.properties &#38;
./bin/kafka-server-start ./etc/kafka/server.properties
./bin/schema-registry-start ./etc/schema-registry/schema-registry.properties
</pre></h2>


<h2>KAFKA 종료방법<br /><pre>
K4M-KAFKA-1 서버로 root유저 접속. 종료 순서가 기동과 역순

cd /bigdata/confluent
./bin/schema-registry-stop ./etc/schema-registry/schema-registry.properties
./bin/kafka-server-stop ./etc/kafka/server.properties
./bin/zookeeper-server-stop etc/kafka/zookeeper.properties &#38;
</pre></h2>


<h2>bottledwater 기동방법<br /><pre>
K4M-PG 서버로 postgres 유저 접속. 
cd /postgresql/bottledwater-pg
./bottledwater --postgres=postgres://localhost/replicadb --slot=test --broker=K4M-KAFKA-1:9092 --schema-registry=http://K4M-KAFKA-1:8081
</pre></h2>
</body>
</html>
