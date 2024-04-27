### KeyFile 생성

1. replica.key 생성
  
  - `openssl rand -base64 756 > replica.key`
    
2. 각 container에 replica.key 파일 복사
  
  - mongo-primary, mongo-secondary, mongo-arbiter 각각 volume 걸린 폴더에 replica.key 파일 복사
    
3. replica.key 권한 및 소유자 변경
  
  - `chmod 400 replica.key`
    
  - `chown 999:999 replica.key`
    
    - 복사하면서 소유자가 변경될 수 있으므로 주의
      

### KeyFile 적용

1. docker-compose.yml 파일 수정
  
  - `command: "--bind_ip_all --replSet rs0 --keyFile /data/db/replica.key"`
    
    - mongo-primary, mongo-seconday, mongo-arbiter 모두 설정
      
    - replica.key 위치는 container 내부 위치로 적어야 함
      
2. container 재기동
  
  - mongo-primary, mongo-secondary, mongo-arbiter container 재기동
    

### 테스트

1. 인증없이 mongoDB 접속 시 에러 확인
  
  - 각 container 접속 후 아래 command 입력
    
    - `mongo`
      
    - `show dbs;`
      
    - `rs.status();`
      
  - 위 command 입력 시 아래 에러 메세지 발생 확인
    
    - `there are no users authenticated`
      
2. 인증키 적용 확인
  
  - 각 container 접속 후 아래 command 입력
    
    - `mongo -u root -p 1234qweR! -authenticationDatabase admin`
      
    - `show dbs;`
      
    - `rs.status();`
      
3. 툴로 접속 시 Authentication 설정 필요
  
  - ![image](https://github.com/hjldeveloper/docs/assets/167616670/1003d36a-d3e3-4907-b621-affe1d6e520b)
