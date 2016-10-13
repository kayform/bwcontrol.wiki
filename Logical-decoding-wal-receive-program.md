## Log 수신 도구

### 1.**pg_recvlogical**

1. Feature
 - 초기 Query 전송
 - replication slot 생성
 - replication slot 소멸
 - output plugin 지정
 - Option 전송
 - Logical log streaming loop

2. Host내에서 UNIX domain socket 사용(pg_hba.conf 참조, 원격가능)


### 2.**bottledwater-pg**
