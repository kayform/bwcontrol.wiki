<body>
<a name="Replication-Sequence"></a>
<h1 >Replication Sequence<a href="#Replication-Sequence" class="wiki-anchor">&para;</a></h1>

<h2 >1. interface sequence<a href="#1-interface-sequence" class="wiki-anchor">&para;</a></h2>


<p><strong>1-1. 동기화 테이블 추가</strong></p>


<p><img src="https://github.com/kayform/bwcontrol/blob/master/images/Sequence_bw_platform.png" alt="" /></p>


<p><b>Control/Changing Data Flow</b></p>


<p>1. sql 사용자 인터페이스로 부터 동기화 테이블 추가<br />2. bwcontrol: 해당 테이블명을 tbl_mapps에 추가<br />3. bwcontrol: botteldwater 실행<br />4. bwcontrol: kafka connect로 topic list 전달(tbl_mapps 참조)<br />5. bottledwater: 해당 database에 접속하여 tbl_mapps 정보 획득<br />6. Replication slot 생성<br />7. bottledwater: tbl_mapps result로 동기화 테이블 리스트 구성<br />8. postgresql: transaction event 발생<br />9. postgresql: bottledwater output plugin에 avro encoding요청(callback)<br />10.bottledwater-output plugin: avro encoding후 반환<br />11.postgresql:encoding된 replication data를 bottledwater에 전송<br />12.bottledwater: 데이터 레코드별 정보 추출 및 동기화 테이블 여부 판단<br />13.bottledwater: kafka broker로 전송<br />14.kafka connect: kakfa broker로 부터 데이터 pull</p>


<p><strong>1-2. 동기화 테이블 삭제</strong></p>


<p><img src="https://github.com/kayform/bwcontrol/blob/master/images/Sequence_bw_platform3.png" alt="" /></p>


<p><b>Control/Changing Data Flow</b></p>


<p>1. sql 사용자 동기화 테이블 삭제 요청<br />2. bwcontrol: 해당 테이블명을 tbl_mapps에서 삭제<br />3. bwcontrol: botteldwater Reload signal 전달<br />4. bottledwater: 해당 database에 접속하여 tbl_mapps 정보 획득<br />5. Replication map update<br />6. bwcontrol: kafka connect로 topic list 전달(tbl_mapps 참조)</p>


<p><strong>1-3. Kafka connect 생성</strong></p>


<p><img src="https://github.com/kayform/bwcontrol/blob/master/images/Sequence_bw_platform2.png" alt="" /></p>


<p><b>Control/Changing Data Flow</b></p>


<p>1. sql 사용자 초기화 실행<br />2. bwcontrol: kafka connect에 초기값 요청<br />3. bwcontrol: kafka connect에 연결/설정 정보 생성<br />4. bwcontrol: kafka connect에 kafka connection 생성 요청<br />5. bwcontrol: kafka con_config table에 connection 메타정보 입력</p>
</body>
</html>
