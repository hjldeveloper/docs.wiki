1. redis.conf 구성
  

- ```redis-master1.conf
  port 7001
  requirepass 1234qweR!
  masterauth 1234qweR!
  cluster-enabled yes
  cluster-config-file node.conf
  cluster-announce-ip redis-master1
  cluster-node-timeout 3000
  # appendonly yes
  # appendfilename redis-master1.aof
  save 60 1
  dbfilename redis-master1.rdb
  loglevel debug
  logfile /var/log/redis.log
  ```
  
  - port 규칙
    
    - master: 7001 ~ 7003
      
    - slave: 7011 ~ 7013
      
  - redis 버전 7 이상부터 cluster-announce-ip 로 설정해 놓은 hostname으로 외부 접근 가능
    
  - loglevel
    
    ![image](https://github.com/hjldeveloper/docs/assets/167616670/44a34952-1e6d-4632-a532-4a00891db7e5)
    

2. redis-cluster 접속
  
  - redis-cli -p [포트번호] -a [패스워드] -c
    

3. 고가용성 구성 확인
  
  - redis 접속 후 아래 command로 확인
    
    - ```
      INFO replication
      cluster info
      cluster nodes
      ```
      

4. set / get
  
  - set [key] [value]
    
  - get [key]
    
    - ![image](https://github.com/hjldeveloper/docs/assets/167616670/d75db3b5-7dc0-448d-adcd-b3cf0fb42974)