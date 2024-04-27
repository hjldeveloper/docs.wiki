# [개선] MariaDB galera 구조 (2node) 자동 복구 컨테이너 개발

## 1. 이슈 사항 : MariaDB galera 구조에서 서버 재기동 or 컨테이너 재기동 시 grastate.dat 파일로 인한 정상 재기동이 불가한 이슈

 - Galera Cluster는 sync방식으로 둘 이상의 DB가 서로를 의존하며 구동되고 있다.
 - grastate.dat : Active-Active 구조 상 DB Node 중 마지막에 Dead 상태인 DB를 표시한다.
 - 이 파일에서 safe_to_bootstrap 값을 확인하면 된다. 이 부분이 '1'의 값을 가지고 있으면 마지막으로 죽은 node를 표시하므로 이 node를 기준으로 복구를 진행한다.
 - safe_to_bootstrap 값이 '1'인 노드에서 먼저 '--wsrep-new-cluster' 옵션을 통해 mariaDB 를 galera cluster로 구성한 뒤 나머지 노드들은 일반적으로 시작해준다.
 - 본 문서는 10.1.14.154(node A), 10.1.14.153(node B) 서버 신한금융투자기반 Maria DB Galera 구조 기준으로 작성되었다.

## 2. galara cluster

```bash
[root@SCM ShinhanInvest]# docker service ls | grep maria
qt788eoc2c08        shv-maria-A_shv_maria-master    replicated          1/1                 maria_my:V10.3.6             *:13306->3306/tcp
s5iwtapqesuz        shv-maria-B_shv_maria-slave     replicated          1/1                 maria_my:V10.3.6             *:23306->3306/tcp
[root@SCM ShinhanInvest]#
[root@SCM ShinhanInvest]# docker service ps shv-maria-A_shv_maria-master
ID                  NAME                             IMAGE               NODE                DESIRED STATE       CURRENT STATE          ERROR               PORTS
6e6dv8f6dyli        shv-maria-A_shv_maria-master.1   maria_my:V10.3.6    SCM                 Running             Running 21 hours ago
[root@SCM ShinhanInvest]# docker service ps shv-maria-B_shv_maria-slave
ID                  NAME                            IMAGE               NODE                DESIRED STATE       CURRENT STATE          ERROR               PORTS
82r6v326vjtr        shv-maria-B_shv_maria-slave.1   maria_my:V10.3.6    AI                  Running             Running 19 hours ago
```
 - 아래는 정상적인 galera cluster 구조일 때의 각 노드의 grastate.dat 파일이다.
```bash
[root@SCM MariaDB]# cat /home/shv/maria/db/grastate.dat
# GALERA saved state
version: 2.1
uuid:    bffad9a6-04b5-11ec-9713-c33c3dafb0f2
seqno:   -1
safe_to_bootstrap: 0
```
```bash
[root@AI MariaDB]# cat /home/shv/maria/db2/grastate.dat
# GALERA saved state
version: 2.1
uuid:    bffad9a6-04b5-11ec-9713-c33c3dafb0f2
seqno:   -1
safe_to_bootstrap: 0
```
 - 먼저 10.1.14.154(node A)에 실행 중인 maria 컨테이너에 접속해본다.
```bash
[root@SCM MariaDB]# docker ps | grep maria
0bcd1bdb3bcb        maria_my:V10.3.6             "/home/my-entrypoint…"    4 minutes ago       Up 4 minutes        3306/tcp, 4444/tcp, 4567-4568/tcp    shv-maria-A_shv_maria-master.1.6e6dv8f6dylifgy8abu3u2vlq
[root@SCM MariaDB]#
[root@SCM MariaDB]# docker exec -it 0bcd1bdb3bcb bash
```
 - 10.1.14.154(node A) 기준으로 galera cluster 를 구성했기 때문에 컨테이너 기동 시 '--wsrep-new-cluster' 옵션을 주고 maria를 실행시킨 것을 확인할 수 있다.
```bash
root@shv_maria-master:/# ps -ef
UID        PID  PPID  C STIME TTY          TIME CMD
mysql        1     0  0 12:56 ?        00:00:01 mysqld --wsrep-new-cluster
root       118     0  0 13:02 pts/0    00:00:00 bash
root       123   118  0 13:02 pts/0    00:00:00 ps -ef
```
 - 'mysql -u isac2 -p' 명령어를 통해 DB에 직접 접근한 뒤 아래의 galera 관련 db status를 확인한다.

 1. **wsrep_cluster_size** : galera cluster로 구성된 node 개수
 2. **wsrep_cluster_state_uuid** : galera cluster 의 uuid, 구성된 노드 모두 같은 값을 가진다. (grastate.dat에서도 확인 가능)
 3. **wsrep_cluster_status** : 구성된 노드 모두 Primary로 표시되어야 함
 4. **wsrep_incoming_addresses** : galera cluster로 구성된 node(shv_maria-master:3306,shv_maria-slave:3306)

```sql
MariaDB [(none)]>show status like 'wsrep%';
+------------------------------+--------------------------------------------+
| Variable_name                | Value                                      |
+------------------------------+--------------------------------------------+
| wsrep_apply_oooe             | 0.014354                                   |
| wsrep_apply_oool             | 0.000000                                   |
| wsrep_apply_window           | 1.014354                                   |
| wsrep_causal_reads           | 0                                          |
| wsrep_cert_deps_distance     | 9.873206                                   |
| wsrep_cert_index_size        | 44                                         |
| wsrep_cert_interval          | 0.031100                                   |
| wsrep_cluster_conf_id        | 2                                          |
| wsrep_cluster_size           | 2                                          |
| wsrep_cluster_state_uuid     | bffad9a6-04b5-11ec-9713-c33c3dafb0f2       |
| wsrep_cluster_status         | Primary                                    |
| wsrep_commit_oooe            | 0.000000                                   |
| wsrep_commit_oool            | 0.000000                                   |
| wsrep_commit_window          | 1.000000                                   |
| wsrep_connected              | ON                                         |
| wsrep_desync_count           | 0                                          |
| wsrep_evs_delayed            |                                            |
| wsrep_evs_evict_list         |                                            |
| wsrep_evs_repl_latency       | 0/0/0/0/0                                  |
| wsrep_evs_state              | OPERATIONAL                                |
| wsrep_flow_control_paused    | 0.000000                                   |
| wsrep_flow_control_paused_ns | 0                                          |
| wsrep_flow_control_recv      | 0                                          |
| wsrep_flow_control_sent      | 0                                          |
| wsrep_gcomm_uuid             | 89465d65-0621-11ec-8902-3bbdced5beb4       |
| wsrep_incoming_addresses     | shv_maria-master:3306,shv_maria-slave:3306 |
| wsrep_last_committed         | 32229                                      |
| wsrep_local_bf_aborts        | 0                                          |
| wsrep_local_cached_downto    | 31812                                      |
| wsrep_local_cert_failures    | 0                                          |
| wsrep_local_commits          | 382                                        |
| wsrep_local_index            | 0                                          |
| wsrep_local_recv_queue       | 0                                          |
| wsrep_local_recv_queue_avg   | 0.000000                                   |
| wsrep_local_recv_queue_max   | 1                                          |
| wsrep_local_recv_queue_min   | 0                                          |
| wsrep_local_replays          | 0                                          |
| wsrep_local_send_queue       | 0                                          |
| wsrep_local_send_queue_avg   | 0.002584                                   |
| wsrep_local_send_queue_max   | 2                                          |
| wsrep_local_send_queue_min   | 0                                          |
| wsrep_local_state            | 4                                          |
| wsrep_local_state_comment    | Synced                                     |
| wsrep_local_state_uuid       | bffad9a6-04b5-11ec-9713-c33c3dafb0f2       |
| wsrep_protocol_version       | 8                                          |
| wsrep_provider_name          | Galera                                     |
| wsrep_provider_vendor        | Codership Oy <info@codership.com>          |
| wsrep_provider_version       | 25.3.23(r3789)                             |
| wsrep_ready                  | ON                                         |
| wsrep_received               | 47                                         |
| wsrep_received_bytes         | 32729                                      |
| wsrep_repl_data_bytes        | 292724                                     |
| wsrep_repl_keys              | 1620                                       |
| wsrep_repl_keys_bytes        | 22128                                      |
| wsrep_repl_other_bytes       | 0                                          |
| wsrep_replicated             | 382                                        |
| wsrep_replicated_bytes       | 340200                                     |
| wsrep_thread_count           | 2                                          |
+------------------------------+--------------------------------------------+
58 rows in set (0.002 sec)
```

## 3. docker image 
 - grastate.dat 을 기준으로 galera를 구성하는 docker image를 생성한다.
 - 먼저 기존의 docker-entrypoint.sh 을 복사하여 다른 이름(여기서는 my-entrypoint.sh로 저장)으로 저장한 뒤 아래와 같이 수정한다.
```bash
[root@SCM MariaDB]#vi my-entrypoint.sh
#!/bin/bash
# 오류시 스크립트 종료
set -eo pipefail
shopt -s nullglob

# if command starts with an option, prepend mysqld
#if [ "${1:0:1}" = '-' ]; then
#   set -- mysqld "$@"
#fi

# 기존 grastate.dat파일을 확인하여 노드가 죽은 시점을 판단
SAFE_TO_BOOTSTRAP="$(sed -n 5p /var/lib/mysql/grastate.dat)"
BOOT_NUM="${SAFE_TO_BOOTSTRAP#*: }"

# safe_to_bootstrap이 '1' 이면 '-- mysqld --wsrep-new-cluste' 옵션으로 maria를 기동하며 '0' 인 경우는 일반적으로 maria를 기동한다.
if [ "$BOOT_NUM" = '1' ]; then
    set -- mysqld --wsrep-new-cluster
elif [ "$BOOT_NUM" = '0' ];then
    set -- mysqld
fi
.
.
```

 - 기존의 Dockerfile 에서 다른 이름으로 저장한 my-entrypoint.sh을 컨테이너의 원하는 경로에 복사해준다.
 - 컨테이너가 기동시 실행될 my-entrypoint.sh 을 entrypoint로 설정한다.
```bash
.
.
COPY my-entrypoint.sh /home/my-entrypoint.sh
.
.
ENTRYPOINT ["/home/my-entrypoint.sh"]

```

 - 수정된 dockerfile로 이미지를 빌드하여 서비스를 생성해준다.
 - 여기서는 maria_my:V10.3.6 라는 이미지로 생성하였다.


## 4. 재기동 테스트
 - 먼저 node B(10.1.14.154)에 올라와있는 mariaDB service 를 down 시킨다.
```bash
[root@SCM MariaDB]# docker stack ls
NAME                SERVICES            ORCHESTRATOR
portainer           2                   Swarm
shv-admin           1                   Swarm
shv-api             1                   Swarm
shv-be              1                   Swarm
shv-maria-A         1                   Swarm
shv-maria-B         1                   Swarm
shv-mongo           3                   Swarm
shv-redis           6                   Swarm
shv-soe             1                   Swarm
[root@SCM MariaDB]#
[root@SCM MariaDB]#
[root@SCM MariaDB]# docker stack rm shv-maria-B
Removing service shv-maria-B_shv_maria-slave
Removing config shv-maria-B_mariadb_conf2
[root@SCM MariaDB]#
```
 - node B 가 down 됬을 때의 node A 의 grastate.dat
```bash
[root@SCM MariaDB]# cat /home/shv/maria/db/grastate.dat
# GALERA saved state
version: 2.1
uuid:    bffad9a6-04b5-11ec-9713-c33c3dafb0f2
seqno:   -1
safe_to_bootstrap: 1
```

 - node B 가 down 됬을 때의 node B 의 grastate.dat
```bash
[root@AI ~]# cat /home/shv/maria/db2/grastate.dat
# GALERA saved state
version: 2.1
uuid:    bffad9a6-04b5-11ec-9713-c33c3dafb0f2
seqno:   33124
safe_to_bootstrap: 0
```

 - 위를 통해 마지막까지 살아있는 node A 의 safe_to_bootstrap 값이 '1'로 변경된 것을 확인할 수 있다.
 - 다시 node B 의 service를 up 시켜본다.

```bash
[root@SCM ShinhanInvest]# docker stack deploy -c docker-compose-db-maria-B.yml shv-maria-B
Creating config shv-maria-B_mariadb_conf2
Creating service shv-maria-B_shv_maria-slave
[root@SCM ShinhanInvest]#
[root@SCM ShinhanInvest]# docker service ls | grep maria
qt788eoc2c08        shv-maria-A_shv_maria-master    replicated          1/1                 maria_my:V10.3.6             *:13306->3306/tcp
yc7gcomslmul        shv-maria-B_shv_maria-slave     replicated          1/1                 maria_my:V10.3.6             *:23306->3306/tcp
```
```bash
[root@SCM ShinhanInvest]# cat /home/shv/maria/db/grastate.dat
# GALERA saved state
version: 2.1
uuid:    bffad9a6-04b5-11ec-9713-c33c3dafb0f2
seqno:   -1
safe_to_bootstrap: 0
```
 - node A의 safe_to_bootstrap 값이 '0'으로 바뀌면서 node B에서 서비스가 정상적으로 올라온 것을 확인할 수 있다.
 - 반대로 node A를 down 시킨뒤 grastate.dat 값을 확인해보고 다시 올리면 정상적으로 올라오는 것을 확인할 수 있다.


## 5. 정리 및 유의사항
 
 - 본 galera 구조는 active-active 의 2 node로 구성되어 있다.
 - 처음 서비스를 구축할 때 어느 한쪽을 '--wsrep-new-cluster' 옵션으로 galera cluster를 구성해야 한다.
 - safe_to_bootstrap 값이 '1'인 node 가 가장 마지막에 죽은 node로 최신의 data를 가지고 있다. 그러므로 해당 node를 기준으로 cluster를 구성한다.
 - 둘 중 어느한쪽만 죽는다면 이미 galera cluster가 구성되어 있으므로 재기동 시 옵션없이 일반적으로 maria를 시작해준다.
 - 만약 두개의 node가 모두 죽는다면 safe_to_bootstrap 값이 '1'인 node를 찾아서 해당 node에서 먼저 galera를 구성하도록 한다.