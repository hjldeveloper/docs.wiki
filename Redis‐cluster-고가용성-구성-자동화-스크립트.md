- redis-cluster 고가용성 구성 스크립트 생성 [create-cluster.sh]
  
  ```
  #!/bin/bash
  function func_constructor() {
      HOST_NAME="$(hostname)"
      HOST_PORT=$(cat /redis-stack.conf | grep port | cut -d ' ' -f2)
      AUTH="1234qweR!"
      MASTER1="redis-master1:7001"
      MASTER2="redis-master2:7002"
      MASTER3="redis-master3:7003"
      SLAVE1="redis-slave1:7011"
      SLAVE2="redis-slave2:7012"
      SLAVE3="redis-slave3:7013"
      NODES=("$MASTER1" "$MASTER2" "$MASTER3" "$SLAVE1" "$SLAVE2" "$SLAVE3")
      MASTER1_HOST_NAME=$(echo $MASTER1 | cut -d ':' -f1 )
      red="\033[1;31m"
      green="\033[1;32m"
      purple="\033[1;35m"
      cyan="\033[1;36m"
      white="\033[0;0m"
  }
  
  function func_result_check () {
      local result=99
      local result=$1
      if [ "$result" -eq 0 ]; then
          sleep 1
      else
          echo -e "${red}======================================${white}"
          echo -e "${red}===== REDIS CREATE CLUSTER: FAIL =====${white}"
          echo -e "${red}======================================${white}"
          exit 1
      fi
  }
  
  function func_check_ping_all_node () {
      for node in "${NODES[@]}"; do
          NODE_NAME=$(echo "$node" | cut -d ":" -f1)
          NODE_PORT=$(echo "$node" | cut -d ":" -f2)
          func_request_ping "$NODE_NAME" "$NODE_PORT"
          func_result_check $?
          local NODE_NAME=""
          local NODE_PORT=""
      done
      return 0
  }
  
  function func_request_ping () {
      for i in {1..10}; do
          local PING_RESULT=""
          PING_RESULT=$(echo -e "auth ${AUTH}\nPING" | redis-cli -h "$NODE_NAME" -p "$NODE_PORT" -c)
          PING_RESULT=$(echo $PING_RESULT | cut -d " " -f2)
          local LOG_NAME="$NODE_NAME (Trying Count $i) PING=>$PING_RESULT"
          if [ $PING_RESULT == "PONG" ]; then
              echo -e "$green$LOG_NAME SUCCESS$white"
              return 0
          else
              echo -e "$red$LOG_NAME FAIL$white"
              sleep 1
          fi
      done
      return 1
  }
  
  function func_create_cluster () {
      echo func_create_cluster
      echo "yes" | redis-cli --cluster create "$MASTER1" "$MASTER2" "$MASTER3" -a "$AUTH"
      func_result_check $?
      echo "yes" | redis-cli --cluster add-node $SLAVE1 $MASTER1 --cluster-slave -a "$AUTH"
      func_result_check $?
      echo "yes" | redis-cli --cluster add-node $SLAVE2 $MASTER2 --cluster-slave -a "$AUTH"
      func_result_check $?
      echo "yes" | redis-cli --cluster add-node $SLAVE3 $MASTER3 --cluster-slave -a "$AUTH"
      func_result_check $?
      return 0
  }
  
  function func_ready () {
      for i in {10..1}; do
          echo "Check Redis Ready ${i}..."
          sleep 1
          if [ ${i} -eq 1 ]; then
              echo -e "${purple}===== REDIS CLUSTER Check Start... =====${white}"
          fi
      done
  }
  
  function func_get_cluster_info () {
      cluster_state=$(echo -e "auth $AUTH\ncluster info" | redis-cli -h "$HOST_NAME" -p "$HOST_PORT" | grep cluster_state | cut -d ':' -f2)
      cluster_size=$(echo -e "auth $AUTH\ncluster info" | redis-cli -h "$HOST_NAME" -p "$HOST_PORT" | grep cluster_size)
  
      echo -e "${purple}cluster_state:${cluster_state}${white}"
      echo -e "${purple}${cluster_size}${white}"
  }
  
  function main () {
      func_constructor
      func_ready
      func_check_ping_all_node
      func_get_cluster_info
      if [[ "$cluster_state" =~ "ok" ]]; then
          echo -e "${cyan}================================================${white}"
          echo -e "${cyan}===== REDIS CLUSTER has already succeeded. =====${white}"
          echo -e "${cyan}================================================${white}"
          exit 0
      elif [[ "$cluster_state" =~ "fail" ]] && [[ ! "$cluster_size" =~ "cluster_size:3" ]]; then
          echo -e "${purple}===== REDIS CREATE CLUSTER start =====${white}"
          echo -e "${purple}===== Command Node is $MASTER1_HOST_NAME =====${white}"
          if [ "$HOST_NAME" == "$MASTER1_HOST_NAME" ]; then
              func_create_cluster
              if [ $? -eq 0 ]; then
                  echo -e "${green}=========================================${white}"
                  echo -e "${green}===== REDIS CREATE CLUSTER: SUCCESS =====${white}"
                  echo -e "${green}=========================================${white}"
                  exit 0
              fi
          fi
          exit 0
      else
          echo -e "${red}===============================${white}"
          echo -e "${red}===== REDIS CLUSTER: FAIL =====${white}"
          echo -e "${red}===============================${white}"
          exit 1
      fi
  }
  
  main
  ```
  
- docker build 파일에 고가용성 구성 스크립트 추가하여 container 내부에 copy
  
  ```
  FROM redis/redis-stack-server:7.0.6-RC9
  MAINTAINER Hansol
  
  ARG DEPLOY_PATH
  
  RUN \
      mkdir -p /var/log/redis && \
      touch /var/log/redis/redis.log
  
  ENV LC_ALL=C.UTF-8
  
  RUN apt-get update && apt-get install -y vim net-tools && apt-get install -y curl
  
  COPY ./deploy/redis-cluster/create-cluster.sh /create-cluster.sh
  
  COPY ./deploy/redis-cluster/entrypoint.sh /entrypoint.sh
  
  ENTRYPOINT ["/entrypoint.sh"]
  ```
  
- entrypoint.sh에 고가용성 스크립트 실행 command 추가 [entrypoint.sh]
  
  ```
  #!/usr/bin/dumb-init /bin/sh
  echo "===== Redis entrypoint Start... ====="
  ### docker entrypoint script, for starting redis stack
  BASEDIR=/opt/redis-stack
  cd ${BASEDIR}
  
  CMD=${BASEDIR}/bin/redis-server
  if [ -f /redis-stack.conf ]; then
      CONFFILE=/redis-stack.conf
  fi
  
  if [ -z "${REDIS_DATA_DIR}" ]; then
      REDIS_DATA_DIR=/data
  fi
  
  # when running in redis-stack (as opposed to redis-stack-server)
  if [ -f ${BASEDIR}/nodejs/bin/node ]; then
      ${BASEDIR}/nodejs/bin/node -r ${BASEDIR}/share/redisinsight/api/node_modules/dotenv/config share/redisinsight/api/dist/src/main.js dotenv_config_path=${BASEDIR}/share/redisinsight/.env &
  fi
  
  if [ -z "${REDISEARCH_ARGS}" ]; then
  REDISEARCH_ARGS="MAXSEARCHRESULTS 10000 MAXAGGREGATERESULTS 10000"
  fi
  
  if [ -z "${REDISGRAPH_ARGS}" ]; then
  REDISGRAPH_ARGS="MAX_QUEUED_QUERIES 25 TIMEOUT 1000 RESULTSET_SIZE 10000"
  fi
  
  /create-cluster.sh &\
  ${CMD} \
  ${CONFFILE} \
  --dir ${REDIS_DATA_DIR} \
  --protected-mode no \
  --daemonize no \
  --loadmodule /opt/redis-stack/lib/redisearch.so ${REDISEARCH_ARGS} \
  --loadmodule /opt/redis-stack/lib/redisgraph.so ${REDISGRAPH_ARGS} \
  --loadmodule /opt/redis-stack/lib/redistimeseries.so ${REDISTIMESERIES_ARGS} \
  --loadmodule /opt/redis-stack/lib/rejson.so ${REDISJSON_ARGS} \
  --loadmodule /opt/redis-stack/lib/redisbloom.so ${REDISBLOOM_ARGS} \
  ${REDIS_ARGS}
  ```

**container 기동 시 entrypoint.sh가 실행되면서 create-cluster.sh 스크립트가 실행되어 고가용성 구성이 맺어짐**