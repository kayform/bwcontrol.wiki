<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<body>
<a name="BWControl-Plugin-Flow"></a>
<h1 >BWControl Plugin - Flow<a href="#BWControl-Plugin-Flow" class="wiki-anchor">&para;</a></h1>
<h2 ><b>1.카프카 연결 설정</b><a href="#1카프카-연결-설정" class="wiki-anchor">&para;</a></h2>
<h3 ><strong>Synopsis</strong><a href="#Synopsis" class="wiki-anchor">&para;</a></h3>
<pre><code>Postgresql의 동기화 테이블 정보로부터 Kafka Topic의 맵핑정보를 Kafka Connect와 공유하기위한 연결설정으로<br /> Kafka connect에 Connection을 생성/삭제하여 Bigdata 연결 정보 및 Kafka Broker의 Topic 정보등을 전달</code></pre>
<h3 ><strong>Prototype</strong><a href="#Prototype" class="wiki-anchor">&para;</a></h3>
<blockquote>
pg_create_ingest_table(text connection name);<br/>pg_delete_ingest_table(text connection name);
</blockquote>
<blockquote>
<a href="http://222.110.153.159/boards/82/topics/82" class="external">API정의서 참조</a>
</blockquote>
<h3 ><strong>Flow chart</strong><a href="#Flow-chart" class="wiki-anchor">&para;</a></h3>
<pre><code><img src="https://github.com/kayform/bwcontrol/blob/master/Flowchart_kafka_connect_request.png" alt="" /></code></pre>
	<a name="2동기화-테이블-매핑"></a>
<h2 ><b>2.동기화 테이블 매핑</b><a href="#2동기화-테이블-매핑" class="wiki-anchor">&para;</a></h2>
	<a name="Synopsis-2"></a>
<h3 ><strong>Synopsis</strong><a href="#Synopsis-2" class="wiki-anchor">&para;</a></h3>
	<pre><code>Postgresql의 동기화 테이블 정보를 설정하고 Replication client(bottledwater process)을 <br /> 실행/중지하거나 변경된 테이블 리스트를 갱신 요청 Kafka connect에 Connection URL에 PUT request를 <br /> 이용하여 변경된 동기화 테이블 리스트 및 기타 Kafka connect의 설정정보를 반영.</code></pre>
	<a name="Prototype-2"></a>
<h3 ><strong>Prototype</strong><a href="#Prototype-2" class="wiki-anchor">&para;</a></h3>
<blockquote>
	<p>pg_add_ingest_table(text table name, int db_type, int operation, text option);<br />pg_del_ingest_table(text table name);</p>
</blockquote>
	<a name="Parameter-Return-value-2"></a>
<h3 ><strong>Parameter, Return value</strong><a href="#Parameter-Return-value-2" class="wiki-anchor">&para;</a></h3>
<blockquote>
	<p><a href="http://222.110.153.159/boards/82/topics/82" class="external">API정의서 참조</a></p>
</blockquote>
	<a name="Flow-chart-2"></a>
<h3 ><strong>Flow chart</strong><a href="#Flow-chart-2" class="wiki-anchor">&para;</a></h3>
	<pre><code><img src="https://github.com/kayform/bwcontrol/blob/master/Flowchart_kafka_connect_request2.png" alt="" /><br /><img src="https://github.com/kayform/bwcontrol/blob/master/Flowchart_kafka_connect_request3.png" alt="" /></code></pre>
	<a name="3동기화-중단실행"></a>
<h2 ><b>3.동기화 중단/실행</b><a href="#3동기화-중단실행" class="wiki-anchor">&para;</a></h2>
	<a name="Synopsis-3"></a>
<h3 ><strong>Synopsis</strong><a href="#Synopsis-3" class="wiki-anchor">&para;</a></h3>
	<pre><code>Database내의 매핑된 테이블의 변경 데이터를 동기화 중지 또는 재시작</code></pre>
	<a name="Prototype-3"></a>
<h3 ><strong>Prototype</strong><a href="#Prototype-3" class="wiki-anchor">&para;</a></h3>
<blockquote>
	<p>pg_suspend_ingest();<br />pg_resume_ingest();</p>
</blockquote>
	<a name="Parameter-Return-value-3"></a>
<h3 ><strong>Parameter, Return value</strong><a href="#Parameter-Return-value-3" class="wiki-anchor">&para;</a></h3>
<blockquote>
	<p><a href="http://222.110.153.159/boards/82/topics/82" class="external">API정의서 참조</a></p>
</blockquote>
	<a name="Flow-chart-3"></a>
<h3 ><strong>Flow chart</strong><a href="#Flow-chart-3" class="wiki-anchor">&para;</a></h3>
	<pre><code><img src="https://github.com/kayform/bwcontrol/blob/master/Flowchart_kafka_connect_request4.png" alt="" /></code></pre>
	<a name="4동기화-상태-확인"></a>
<h2 ><b>4.동기화 상태 확인</b><a href="#4동기화-상태-확인" class="wiki-anchor">&para;</a></h2>
	<a name="Synopsis-4"></a>
<h3 ><strong>Synopsis</strong><a href="#Synopsis-4" class="wiki-anchor">&para;</a></h3>
	<pre><code>실시간 변경데이터 Streaming의 진행 상태를 확인</code></pre>
	<a name="Prototype-4"></a>
<h3 ><strong>Prototype</strong><a href="#Prototype-4" class="wiki-anchor">&para;</a></h3>
<blockquote>
	<p>pg_get_status_ingest()</p>
</blockquote>
	<a name="Parameter-Return-value-4"></a>
<h3 ><strong>Parameter, Return value</strong><a href="#Parameter-Return-value-4" class="wiki-anchor">&para;</a></h3>
<blockquote>
	<p><a href="http://222.110.153.159/boards/82/topics/82" class="external">API정의서 참조</a></p>
</blockquote>
	<a name="Flow-chart-4"></a>
<h3 ><strong>Flow chart</strong><a href="#Flow-chart-4" class="wiki-anchor">&para;</a></h3>
	<pre><code><img src="https://github.com/kayform/bwcontrol/blob/master/Flowchart_kafka_connect_request5.png" alt="" /></code></pre>
</body>
</html>
