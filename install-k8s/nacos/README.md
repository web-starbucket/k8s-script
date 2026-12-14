# Nacos 集群（prod namespace + MySQL Operator + Ceph RBD）

在现有 `prod` namespace 安装 3 节点 Nacos **3.1.0** 集群。Nacos 持久化配置存入 `nacos_config` MySQL schema，通过 MySQL Operator 读写服务 `mysql-cluster.prod.svc.cluster.local:6446` 访问。MySQL 的数据 PVC 使用 `ceph-rbd`；Nacos Pod 本身不挂 MySQL 数据盘、不共用 PVC。

Nacos 3.x 中客户端 API 和控制台端口分离：客户端 API 为 8848/9848，控制台使用 8080。此清单把三个端口都放在内网 ClusterIP Service；不要直接将 Nacos API 和集群内部端口暴露公网。

## 清单文件

- `nacos-service.yaml`：Nacos 客户端 ClusterIP Service 和 StatefulSet peer Headless Service。
- `nacos-statefulset.yaml`：3 副本集群、内置 headless DNS 服务发现、MySQL 连接、Nacos 鉴权。
- `nacos-pdb.yaml`：自愿中断期间至少保留 2 个 Nacos Pod。

所有 Nacos 资源都安装到 `prod` namespace，不需要为 Nacos 新建 namespace。业务 namespace（`dev`、`gray`、`prod`）中的应用可共同连接 `nacos.prod.svc.cluster.local:8848`，再通过 Nacos 自己的 namespace/group/cluster 概念隔离服务和配置。

## 架构与多 Pod 调用

```text
多个 Nacos 客户端 ──► nacos.prod.svc.cluster.local:8848 / 9848
                                  │
                      ┌───────────┼───────────┐
                      ▼           ▼           ▼
                    nacos-0     nacos-1     nacos-2
                      │           │           │
                      └────集群协调/配置一致性───┘
                                  │
                                  ▼
           mysql-cluster.prod.svc.cluster.local:6446
                                  │
                         MySQL Ceph RBD PVC
```

Nacos 是**服务注册/发现控制面**，不代理业务请求。多个同名服务 Pod 各自向 Nacos 注册实例；消费者查询健康实例列表，再由 Spring Cloud LoadBalancer、Dubbo 等客户端负载均衡器**每次选一个实例**调用。若直接请求 Kubernetes Service DNS，则由 Kubernetes Service 选一个后端 Pod，不经 Nacos。两种方式应按应用统一选择，避免双层发现造成诊断混淆。

## 端口

| 端口 | 用途 | 暴露范围 |
|---|---|---|
| 8848 | Nacos 客户端 HTTP API | 集群内；需要外部访问再单独暴露 |
| 9848 | Nacos 客户端 gRPC | 客户端节点可达；外部客户端接入也要开放 |
| 8080 | Nacos 3.x 控制台 | 只建议通过受控内网 Gateway 暴露 |
| 9849 | 集群节点间 gRPC | 仅 Nacos 节点/集群网络 |
| 7848 | Raft | 仅 Nacos 集群内部 |

Nacos 3.x 将控制台放在独立的 8080 端口；客户端 SDK 使用 8848 和 gRPC 9848。**不能只暴露 8848 就假设外部 SDK 可用**。不需要集群外访问时保持 ClusterIP，勿将 9849/7848 暴露出去。

控制台地址（集群内）：`http://nacos.prod.svc.cluster.local:8080/index.html`。应用客户端继续连 `nacos.prod.svc.cluster.local:8848`。

## 1. 前置检查

```bash
kubectl get ns prod
kubectl -n prod get svc mysql-cluster
kubectl -n prod get endpointslice -l kubernetes.io/service-name=mysql-cluster
kubectl get sc ceph-rbd
```

确认 Router Service 有 ready endpoints、读写端口是 6446，且 MySQL 里已准备 Nacos 库和用户。为分散 3 个 Pod，建议至少有 3 个可调度 Worker；清单是软反亲和，Worker 不足时 Pod 仍可能共置。

## 2. 创建 MySQL 数据库和用户

先在现有 MySQL 读写 Router 创建数据库和专用用户：

```sql
CREATE DATABASE nacos_config DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'nacos'@'%' IDENTIFIED BY '<强随机密码>';
GRANT ALL PRIVILEGES ON nacos_config.* TO 'nacos'@'%';
FLUSH PRIVILEGES;
```

**导入 schema 必须使用与镜像完全一致的版本。** 本目录已内置官方 v3.1.0 结构：

- `sql/mysql-schema.sql` —— **Nacos 3.1.0 使用这个**（含 `config_info_gray`，且已移除 v2.x 的 `config_info_beta/aggr/tag`）。
- `sql/legacy-nacos2-mysql-schema.sql` —— v2.x 遗留结构，**跑 3.1.0 时不要导入**。

该 v3.1.0 文件不含 `CREATE DATABASE/USE` 语句，执行前必须先选中 `nacos_config` 库。也可自行从官方仓库重新下载校验：

```bash
curl -fL -o mysql-schema.sql \
  https://raw.githubusercontent.com/alibaba/nacos/3.1.0/distribution/conf/mysql-schema.sql
```

用 Navicat 经安全网络隧道连接 MySQL Router 并选择 `nacos_config` 库，执行 `sql/mysql-schema.sql`。若客户端在集群外，可从有 kubeconfig 的管理机单独开端口转发（保持该终端运行）：

```bash
kubectl -n prod port-forward svc/mysql-cluster 13306:6446
```

Navicat 连接 `127.0.0.1:13306`，以管理员账号登录，选择 `nacos_config` 后运行 SQL 文件。导入后必须确认 v3 专有表已建好，否则 Nacos 3.x 启动时 readiness 会返回 500：

```sql
SHOW TABLES FROM nacos_config LIKE 'config_info_gray';
```

确认存在后再将 `nacos` 用户密码录入 Secret。不要在聊天/代码库中写真实密码。若数据库或账号已存在，先检查并授权；schema 含 `DROP TABLE`，仅在新建空库执行。

> 如果是从 Nacos 2.x 库升级，不要直接跑建表脚本；按官方升级手册只做 `ALTER TABLE` 增量变更并备份后再换镜像。

## 3. 创建 Secrets

两个 Secret 均创建在 `prod` namespace：

```bash
# 把 <替换为nacos_config实际密码> 改成 MySQL 中 nacos 用户的真实密码（不要提交到 Git）
kubectl -n prod create secret generic nacos-db-auth \
  --from-literal=username='nacos' \
  --from-literal=password='<替换为nacos_config实际密码>' \
  --dry-run=client -o yaml | kubectl apply -f -

kubectl -n prod create secret generic nacos-auth \
  --from-literal=token="$(openssl rand -base64 48)" \
  --from-literal=identity-key='serverIdentity' \
  --from-literal=identity-value="$(openssl rand -hex 24)" \
  --dry-run=client -o yaml | kubectl apply -f -
```

`nacos-auth` 的 token 和 identity 值必须由三个 Nacos Pod 共用。妥善保管备份；不要每个 Pod 分别生成不同 token。

## 4. 部署到 prod

从本目录逐个应用（也可按此顺序放入 Kustomize）：

```bash
kubectl apply -f nacos-service.yaml
kubectl apply -f nacos-pdb.yaml
kubectl apply -f nacos-statefulset.yaml
kubectl -n prod rollout status statefulset/nacos --timeout=10m
kubectl -n prod get pods,svc,pdb -o wide
```

StatefulSet 镜像为 `registry.cn-global.starbucket.com.cn/starbucket/docker.io/nacos/nacos-server:v3.1.0`。部署前确认该 tag 已推送到仓库且所有节点可拉取。

**apply 后立刻校验端口齐全，再去做 HTTPRoute（第 6.1 节）。** `nacos` Service 必须同时有 8848/9848/8080，Pod 必须声明 `console:8080`；缺 8080 时 `httproute-nacos.yaml` 里 `backendRefs.port: 8080` 解析不到，网关会直接报错，控制台打不开：

```bash
# Service 三个端口
kubectl -n prod get svc nacos -o jsonpath='{range .spec.ports[*]}{.name}{" -> "}{.port}/{.targetPort}{"\n"}{end}'
# Pod 端口（应看到 console:8080）
kubectl -n prod get pod nacos-0 -o jsonpath='{range .spec.containers[0].ports[*]}{.name}:{.containerPort}{"  "}{end}{"\n"}'
# Endpoint 已包含 8080
kubectl -n prod get endpoints nacos -o jsonpath='{range .subsets[*].ports[*]}{.port}{" "}{end}{"\n"}'
```

若线上 Service 缺 8080（历史版本未重新 apply），临时补：

```bash
kubectl -n prod patch svc nacos --type=json \
  -p '[{"op":"add","path":"/spec/ports/-","value":{"name":"console","port":8080,"targetPort":"console","protocol":"TCP"}}]'
```

这只是应急；**务必把本目录 `nacos-service.yaml` 同步到服务器再 apply**，否则下次 apply 会退回没有 8080 的旧版本。

## 5. 验证

```bash
kubectl -n prod get pods -l app.kubernetes.io/name=nacos -o wide
kubectl -n prod get endpoints nacos nacos-headless -o wide
kubectl -n prod logs nacos-0 --tail=100
kubectl -n prod logs nacos-1 --tail=100
kubectl -n prod logs nacos-2 --tail=100

kubectl -n prod run nacos-curl --rm -it --restart=Never \
  --image=curlimages/curl:8.10.1 -- \
  curl -fsS http://nacos.prod.svc.cluster.local:8080/v3/console/health/readiness
```

期望三个 Pod Ready，Service endpoints 指向健康实例。Nacos 3.x 控制台访问默认开启鉴权；请按 v3.1.0 安全配置初始化管理员账号，不要沿用公开示例默认口令。

### 5.1 readiness 返回 500 的排查

readiness 路径 `/v3/console/health/readiness`（8080）与官方 nacos-k8s v3 清单一致，返回 500 表示 **Nacos 自身上报 DOWN**，不是探针写错。按顺序取证：

```bash
# 1. 看真实响应体和启动异常（日志里通常有 SQL/连接类报错）
kubectl -n prod logs nacos-0 --tail=300 | grep -iE 'error|exception|caused by|down|refused|denied'

# 2. 进 Pod 直接问本地健康口，看返回什么
kubectl -n prod exec nacos-0 -- sh -c 'curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:8080/v3/console/health/readiness; curl -s http://127.0.0.1:8080/v3/console/health/readiness'

# 3. 确认 Pod 里读到的 DB 配置和 Router 端点（只看 key 名和 url，不要贴密码）
kubectl -n prod exec nacos-0 -- env | grep -E 'MYSQL_SERVICE_(HOST|PORT|DB_NAME|USER)'

# 4. 从 Nacos Pod 测 MySQL 读写端点连通性
kubectl -n prod exec nacos-0 -- sh -c 'getent hosts mysql-cluster.prod.svc.cluster.local || nslookup mysql-cluster.prod.svc.cluster.local'
```

按结果定位：

| 现象 | 判断 |
|---|---|
| 日志有 `Access denied` / `Communications link failure` / `Unknown database` | DB 账号密码或 `nacos_config` 不对（Secret 与 MySQL 不一致） |
| 日志有 `Table ... doesn't exist`（尤其 `config_info_gray`） | schema 与镜像版本不一致 |
| `getent hosts` 解析不到 `mysql-cluster` | Router Service 名/namespace 与实际不符 |
| 响应体 `status: DOWN` 且提到 raft/cluster/distro | 集群成员未形成；确认 `NACOS_REPLICAS=3` 与实际副本数、三个 Pod 都启动且互相可达 |
| 只有部分 Pod 500 | 单个 Pod 启动未完成或所在节点网络/资源异常 |

排查时可临时放宽探针以便取日志，但**不能把 `readiness` 指向需鉴权的 admin API**（例如 `/nacos/v3/admin/core/state/readiness`），kubelet 无法提供 token，Pod 会永久 NotReady。


## 6. 业务调用方式

在 `dev`、`gray`、`prod` 应用配置中统一使用：

```text
Nacos Server: nacos.prod.svc.cluster.local:8848
客户端 gRPC: 9848
```

应用在 Nacos 中用 `namespace`（建议每环境独立 namespace ID）、`group`、`serviceName`、`clusterName` 区分环境和服务。Kubernetes namespace 不会自动成为 Nacos namespace，需在应用 Nacos 客户端配置中显式设置。各环境的服务注册名建议保持明确，例如 `order-service`，并通过 Nacos namespace/cluster 隔离 DEV/GRAY/PRO。

一次服务调用通常由客户端负载均衡器从健康实例中选择一个 Pod；Nacos 只返回实例列表，不把单次请求广播给所有 Pod。若采用 Kubernetes Service 调用，则客户端不必再通过 Nacos 做服务发现。

### 6.1 通过 Gateway 暴露控制台（`httproute-nacos.yaml`）

与 Apollo Portal 一样，在 `prod` namespace 建 HTTPRoute 挂到 `default/eg` 的 https listener。Nacos 3.x 的控制台与 API 是两个端口，必须按路径分流：

| 路径 | 后端 Service:Port | 内容 |
|---|---|---|
| `/nacos/**` | `nacos:8848` | 服务端 API（`/nacos/v3/admin/**`、`/nacos/v1/**`） |
| `/` | `nacos:8080` | 控制台 Web UI |

规则顺序不能颠倒：Gateway API 按 `rules` 顺序匹配，更具体的 `/nacos` 必须在前，否则所有请求都落到 8080 控制台。

```bash
# 先确认 eg 的 https listener 允许 prod 挂路由
kubectl -n default get gateway eg -o jsonpath='{range .spec.listeners[*]}{.name}{" allowed="}{.allowedRoutes.namespaces.from}{"\n"}{end}'

kubectl apply -f httproute-nacos.yaml
kubectl -n prod describe httproute nacos
```

验证（`<LB-IP>` 是 eg 的 LoadBalancer/NodePort 地址）：

```bash
curl -skI --resolve nacos.obsbot.lan:443:<LB-IP> https://nacos.obsbot.lan/index.html
curl -sk  --resolve nacos.obsbot.lan:443:<LB-IP> https://nacos.obsbot.lan/v3/console/health/readiness
curl -sk  --resolve nacos.obsbot.lan:443:<LB-IP> https://nacos.obsbot.lan/nacos/v3/admin/core/state/liveness
```

> **不要用 `/nacos/` 打开控制台。** Nacos 3.x 的控制台不在 8848 的 `/nacos/` 下；访问 `/nacos/` 会命中 8848，服务端返回 “Nacos Console default port is 8080 …” 的引导提示，这不是故障。控制台请用根路径 `/`（=8080），`/nacos/**` 规则只负责 admin/客户端 API。
>
> 上面第二条健康检查走根路径（8080，与 readiness 探针一致）；第三条带 `/nacos` 前缀走 8848，属 admin API，开启鉴权时未带 accessToken 会返回 401/403——这正说明分流生效，不是路由错误。

要点：

- **集群内 SDK 不要用这个域名**。Nacos 客户端依赖 gRPC 9848、集群内部还有 9849/7848，L7 网关不承载；应用仍连 `nacos.prod.svc.cluster.local:8848`（+9848）。
- 浏览器打开控制台后，若仍有请求 404/502，用 F12 → Network 看它实际请求的路径前缀，按需再补一条 `PathPrefix` 规则到 8848 或 8080。
- 该路由是内网管理入口：`nacos.obsbot.lan` 需要 DNS 解析到 eg 地址、证书覆盖该域名，并且只允许可信网段访问；不要暴露到公网。

## 7. 运维注意

```bash
kubectl -n prod get pods,svc,endpoints,pdb
kubectl -n prod describe pod nacos-0
kubectl -n prod get events --sort-by=.lastTimestamp | tail -30
```

- PodDisruptionBudget `minAvailable: 2` 防止自愿维护时同时驱逐两个成员；不防节点/网络硬故障。
- Nacos 配置持久性依赖 `nacos_config` 和 MySQL Router/后端；需备份该库到 Ceph 之外并定期恢复演练。
- Nacos 配置库依靠外部 MySQL 持久化，StatefulSet 不使用共享 PVC；不要把单个 RBD PVC 挂到多个 Nacos Pod。
- `httproute-nacos.yaml` 只服务浏览器/管理 API（HTTP）。集群外若还要跑 Nacos SDK，需要为 8848 和 gRPC 9848 配置 L4 入口（TCPRoute），不能只靠这条 HTTP 路由；9849/7848 始终留在集群内。