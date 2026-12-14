## Gateway API + Envoy Gateway（K8s 1.33）

### 推荐版本

| 组件 | 版本 |
|------|------|
| Kubernetes | 1.33 |
| Gateway API CRD | **v1.5.1** |
| Envoy Gateway | **v1.8.2** |
| Envoy Proxy | distroless-v1.38.0 |
| Rate Limit | 1e50889b |

默认使用官方镜像 `docker.io/envoyproxy/...`。设置 `IMAGE_REGISTRY` 后按源路径拼接，例如：

`registry.cn-global.starbucket.com.cn/starbucket/docker.m.daocloud.io/envoyproxy/gateway:v1.8.2`

### 脚本一览

| 脚本 | 作用 |
|------|------|
| `sync-images.sh` | （可选）把官方镜像同步到私有仓 |
| `install-eg.sh` | 一键安装 Gateway API + Envoy Gateway |
| `uninstall-gateway.sh` | **一键彻底卸载**（CRD / 命名空间 / Webhook / RBAC） |
| `eg-values.yaml` | Helm values |
| `eg-proxy.yaml` | 数据面镜像 + GatewayClass（默认 **NodePort**） |
| `ensure-envoy-nodeport.sh` | 创建 Gateway 后纠正数据面为 NodePort + Cluster |
| `eg-proxy-loadbalancer.yaml` | （可选）数据面改为 MetalLB LoadBalancer |
| `ensure-envoy-loadbalancer.sh` | （可选）NodePort → MetalLB VIP，等待 EXTERNAL-IP |

---

### 1. （可选）同步镜像到私有仓

```bash
export PRIVATE_REGISTRY=registry.example.com/myproj
docker login <你的仓库域名>
bash sync-images.sh
```

同步后的镜像形如：

```text
${IMAGE_REGISTRY}/docker.m.daocloud.io/envoyproxy/gateway:v1.8.2
${IMAGE_REGISTRY}/docker.m.daocloud.io/envoyproxy/envoy:distroless-v1.38.0
${IMAGE_REGISTRY}/docker.m.daocloud.io/envoyproxy/ratelimit:1e50889b
```

---

### 2. 一键安装

```bash
export GH_PROXY="${GH_PROXY:-https://ghfast.top/}"
# 可选：使用私有仓（与 sync-images.sh 的 PRIVATE_REGISTRY 一致）
# export IMAGE_REGISTRY=registry.example.com/myproj
bash install-eg.sh
```

说明：
- 使用 Gateway API **standard** v1.5.1，并**额外安装 TCPRoute/UDPRoute CRD**（从同版本 experimental 包中只抽出这两条，供 MySQL 等 L4）
- 未设置 `IMAGE_REGISTRY` 时用官方镜像；设置后自动替换控制器与数据面镜像
- 不依赖 `docker.io` 拉 Helm chart（直接用 GitHub release 的 install.yaml）
- CRD / 控制器清单一律拆成**单资源文件**，**严格串行** `kubectl apply`（禁止整包并行，降低 etcd 超时）
- 每个 CRD 会等到 `Established` 后再处理下一个
- 下载失败会自动换 GitHub 代理；脚本内已设置版本号，**不要**在 shell 里用空的 `${GATEWAY_API_VERSION}` / `${TMPDIR}` 手敲 curl

手动下载（变量写死，避免 404）：

```bash
export GH_PROXY=https://ghfast.top/
curl -fL -o /tmp/gateway-api.yaml \
  "${GH_PROXY}https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.5.1/standard-install.yaml"
ls -lh /tmp/gateway-api.yaml   # 约 1MB
```

若安装时出现 `etcdserver: request timed out` / `GOAWAY`：

```bash
# 1) 等 API 恢复
kubectl get --raw=/readyz

# 2) 直接重跑即可（已应用的 CRD 会跳过/幂等；全程串行）
export KUBECTL_TIMEOUT=300s APPLY_RETRIES=8 APPLY_SLEEP=5
bash install-eg.sh
```

可选环境变量：`KUBECTL_TIMEOUT`（默认 180s）、`APPLY_RETRIES`（默认 6）、`APPLY_SLEEP`（默认 3 秒）、`IMAGE_REGISTRY`（私有仓前缀）。

安装后创建入口，并**立刻**纠正数据面 Service（默认 NodePort）：

```bash
kubectl apply -f examples/gateway-http.yaml

bash ensure-envoy-nodeport.sh

kubectl get gateway eg -o wide
kubectl -n envoy-gateway-system get svc -l gateway.envoyproxy.io/owning-gateway-name=eg
```

期望：`TYPE=NodePort`，`externalTrafficPolicy=Cluster`。访问 `http://<任意节点IP>:<NodePort>/`。

需要 **80/443 虚拟 IP** 时，再按 **2.1** 改成 MetalLB（不是默认安装步骤）。

---

### 2.1 （可选）改成 MetalLB LoadBalancer

默认安装是 NodePort。要把入口改成局域网 VIP（默认 **`172.16.10.250:80`**）时，单独执行下面步骤。

**不要占用 `172.16.10.100`**（kube-apiserver keepalived VIP）。`172.16.10.250` 是 MetalLB L2 宣告的另一个 VIP。

#### 步骤

```bash
# 1) 安装 MetalLB + 地址池（默认 172.16.10.250/32）
cd /opt/k8s-script/install-k8s/metallb
# 改 VIP 时先编辑 ipaddresspool.yaml，并同步改 gateway-api/eg-proxy-loadbalancer.yaml 里的 annotation
bash install-metallb.sh

# 2) Gateway 已存在（没有则先 apply）
cd /opt/k8s-script/install-k8s/gateway-api
kubectl apply -f examples/gateway-http.yaml

# 3) 数据面 NodePort → LoadBalancer，等待 EXTERNAL-IP
bash ensure-envoy-loadbalancer.sh
```

脚本会 apply `eg-proxy-loadbalancer.yaml`（同一 `EnvoyProxy/eg-proxy`），并给数据面 Service 加上 annotation `metallb.io/loadBalancerIPs`。

⚠️ **`eg-proxy.yaml` 与 `eg-proxy-loadbalancer.yaml` 定义的是同一个对象**
`EnvoyProxy/envoy-gateway-system/eg-proxy`，只有 `envoyService.type` 不同（NodePort ↔ LoadBalancer）。
**两者互斥，后 apply 的覆盖现网**：本集群当前用 LoadBalancer + VIP `172.16.10.250`，
误 apply `eg-proxy.yaml` 会把数据面 Service 改回 NodePort、MetalLB 停止通告 VIP，
→ 所有 `https://*.obsbot.lan` 入口立即中断。apply 前先核对现网用的是哪套：

```bash
kubectl -n envoy-gateway-system get envoyproxy eg-proxy \
  -o jsonpath='{"type="}{.spec.provider.kubernetes.envoyService.type}{"  policy="}{.spec.provider.kubernetes.envoyService.externalTrafficPolicy}{"\n"}'
kubectl -n envoy-gateway-system get svc -o wide     # EXTERNAL-IP 应为 172.16.10.250
```

期望：

```text
TYPE=LoadBalancer   EXTERNAL-IP=172.16.10.250   PORT(S)=80:xxxxx/TCP
```

`PORT(S)` 里仍会带 NodePort，这是 LoadBalancer 的正常附带端口。对外用 VIP 的 **80/443**，域名 A 记录指到 `172.16.10.250`。

HTTPS：Secret `default/star.obsbot.lan` 已存在时 apply `examples/gateway-http.yaml`（含 443 listener），再确认数据面 Service 出现 443。

#### 改 VIP 地址

同时改三处为同一 IP：

1. `install-k8s/metallb/ipaddresspool.yaml` 的 `addresses`
2. `install-k8s/gateway-api/eg-proxy-loadbalancer.yaml` 的 `metallb.io/loadBalancerIPs`
3. 环境变量 `LB_IP`（可选）：`LB_IP=172.16.10.201 bash ensure-envoy-loadbalancer.sh`

#### 注意（踩过的坑）

| 不要 | 原因 |
|------|------|
| 同时写 `spec.loadBalancerIP` 和 annotation `metallb.io/loadBalancerIPs` | MetalLB 报错，EXTERNAL-IP 永远 pending |
| 写 `loadBalancerClass: metallb` | MetalLB v0.14 原生 manifest **没有** LoadBalancerClass CR |

排查：

```bash
kubectl -n metallb-system get pods
kubectl get ipaddresspool,l2advertisement -n metallb-system
kubectl -n metallb-system logs deploy/controller --tail=40
kubectl -n envoy-gateway-system get svc -l gateway.envoyproxy.io/owning-gateway-name=eg
curl -sI http://172.16.10.250/
```

若要改回 NodePort：`bash ensure-envoy-nodeport.sh`（会重新 apply 默认的 `eg-proxy.yaml`）。

---

### 3. 一键卸载（清理干净）

会删除：全部 `HTTPRoute` / `Gateway` / `GatewayClass`、命名空间 `envoy-gateway-system`、Envoy Gateway 与 Gateway API 的 CRD、Webhook、AdmissionPolicy、相关 ClusterRole。

```bash
# 交互确认
bash uninstall-gateway.sh

# 跳过确认（适合脚本/CI）
bash uninstall-gateway.sh --yes
```

卸载后自检（应无输出）：

```bash
kubectl get ns | grep envoy-gateway || echo "无 envoy-gateway 命名空间"
kubectl get crd | grep -E 'gateway\.(networking|envoyproxy)' || echo "无 gateway 相关 CRD"
```

若提示仍有残留，再执行一次：

```bash
bash uninstall-gateway.sh --yes
```

重装：

```bash
bash install-eg.sh
```

重装后创建 Gateway，再执行 `bash ensure-envoy-nodeport.sh`。若要用 MetalLB，再按 2.1 执行 `bash ensure-envoy-loadbalancer.sh`。

---

### 4. 业务路由：HTTPRoute / GRPCRoute

HTTP 与 gRPC **共用同一个 Gateway**（同一 NodePort），用路径或域名区分。示例见 `examples/`。

#### 4.1 HTTPRoute（HTTP）

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: demo-http
  namespace: default
spec:
  parentRefs:
    - name: eg                 # 挂到 Gateway/eg
  hostnames:
    - "demo.example.com"       # 可选
  rules:
    - matches:
        - path:
            type: PathPrefix   # Exact | PathPrefix | RegularExpression
            value: /app
      backendRefs:
        - name: demo-svc       # Service 名
          port: 8080
```

```bash
kubectl apply -f examples/httproute-demo.yaml
kubectl get httproute -A
# curl -H 'Host: demo.example.com' http://<节点IP>:<NodePort>/app/
```

#### 4.2 GRPCRoute（gRPC）

gRPC 走 HTTP/2，挂在 Gateway 的 **HTTP**（明文）或 **HTTPS**（TLS） listener 上：

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: GRPCRoute
metadata:
  name: demo-grpc
  namespace: default
spec:
  parentRefs:
    - name: eg
  hostnames:
    - "grpc.example.com"
  rules:
    - matches:
        - method:
            service: helloworld.Greeter
            method: SayHello
      backendRefs:
        - name: grpc-svc
          port: 9000
```

```bash
kubectl apply -f examples/grpcroute-demo.yaml
kubectl get grpcroute -A
# grpcurl -plaintext -authority grpc.example.com \
#   <节点IP>:<NodePort> helloworld.Greeter/SayHello
```

后端 Service 的 `port` 必须是 **Service 的 port**（不是 targetPort 名字随意写；与 Service.spec.ports[].port 一致）。

多个服务共用**同一 Gateway 端口**，用路径或域名区分，不必为每个服务开新 NodePort。

HTTP 与 gRPC **要分两个资源**（`HTTPRoute` / `GRPCRoute`），可写在同一 YAML 文件里用 `---` 分隔；不能写进同一个 Route 对象。

日常 gRPC **不必**写 `method.service` / `method.method`，整服务转发只配 `backendRefs` 即可；只有按 RPC 拆到不同后端时才写方法匹配。

#### 4.3 修改响应头 `Server`（如 nginx → Gateway）

后端 Nginx 常返回 `Server: nginx/1.24.0`。Envoy Gateway 默认往往会**透传**上游 `Server`，要在 Gateway 侧改成 `Server: Gateway`。

> 注意：`HTTPRoute` 的 `ResponseHeaderModifier` 对 `Server` 这个特殊头**经常无效**，不要只依赖它。

**方式一（优先）：`ClientTrafficPolicy` 全局改写**

```bash
kubectl apply -f examples/clienttrafficpolicy-server-header.yaml
```

```yaml
apiVersion: gateway.envoyproxy.io/v1alpha1
kind: ClientTrafficPolicy
metadata:
  name: set-server-header
  namespace: default
spec:
  targetRefs:
    - group: gateway.networking.k8s.io
      kind: Gateway
      name: eg
  headers:
    lateResponseHeaders:
      set:
        - name: Server
          value: Gateway
```

验证：

```bash
curl -sI http://<节点IP>:<NodePort>/ | grep -i server
# 期望: server: Gateway
```

**方式二：仍是 nginx 时用 `EnvoyPatchPolicy`（强制 OVERWRITE）**

需先开启控制器的 EnvoyPatchPolicy（`EnvoyGateway` / 配置里）：

```yaml
extensionApis:
  enableEnvoyPatchPolicy: true
```

然后：

```bash
kubectl apply -f examples/envoypatch-server-header.yaml
```

该清单对 listener `default/eg/http` 设置：

- `server_name: Gateway`
- `server_header_transformation: OVERWRITE`

若 Gateway/listener 名不同，改 patch 里的 `name: <ns>/<gateway>/<listener>`。

| 做法 | 说明 |
|------|------|
| `ResponseHeaderModifier` | 对 `Server` 常无效 |
| `ClientTrafficPolicy` late set | 先试，全 Gateway 生效 |
| `EnvoyPatchPolicy` | 最稳，直接改 Envoy HCM |

---

### 5. 常用查看命令

```bash
kubectl get gatewayclass
kubectl get gateway -A -o wide
kubectl get httproute,grpcroute -A
# 路由是否 Accepted
kubectl get httproute,grpcroute -A -o wide
kubectl describe httproute -A
kubectl describe grpcroute -A
kubectl -n envoy-gateway-system get pods,svc
# 确认多节点可访问：应为 type=NodePort externalTrafficPolicy=Cluster
kubectl -n envoy-gateway-system get svc -l gateway.envoyproxy.io/owning-gateway-name=eg \
  -o custom-columns=NAME:.metadata.name,TYPE:.spec.type,POLICY:.spec.externalTrafficPolicy,NODEPORT:.spec.ports[0].nodePort
```

> Kuboard 默认只支持 Ingress，一般看不到 HTTPRoute 图形界面；请用 `kubectl` 或 Routeboard 等 Gateway API 看板。

---

### 6. 查看 Gateway 转发 / 访问日志

转发日志在**数据面 Envoy**（处理流量的 Pod），不在控制面 `envoy-gateway` Deployment。

```bash
# 列出数据面 Pod
kubectl -n envoy-gateway-system get pods -l gateway.envoyproxy.io/owning-gateway-name=eg

# 实时看访问日志（JSON，含 method / path / response_code / route_name / upstream_host）
kubectl -n envoy-gateway-system logs -f \
  -l gateway.envoyproxy.io/owning-gateway-namespace=default,gateway.envoyproxy.io/owning-gateway-name=eg \
  -c envoy

# 只看有 start_time 的访问行并格式化（需本机 jq）
kubectl -n envoy-gateway-system logs \
  -l gateway.envoyproxy.io/owning-gateway-namespace=default,gateway.envoyproxy.io/owning-gateway-name=eg \
  -c envoy --tail=100 | grep start_time | jq
```

日志里重点字段：

| 字段 | 含义 |
|------|------|
| `route_name` | 命中的 HTTPRoute 规则 |
| `upstream_host` / `upstream_cluster` | 转到的后端 |
| `response_code` | 返回码 |
| `:authority` / `method` / `x-envoy-origin-path` | 请求 Host / 方法 / 路径 |

控制面排障（配置下发，不是每条业务请求）：

```bash
kubectl -n envoy-gateway-system logs -f deploy/envoy-gateway
```

默认访问日志打到 Envoy 容器 stdout；若要改格式或送到 Loki/OTel，在 `EnvoyProxy`（如 `eg-proxy`）里配 `spec.telemetry.accessLog`。

#### 6.1 让响应头返回 `x-request-id`（排障用）

访问日志里虽有 `x-request-id`，但 **Envoy 默认不会把它写回响应头**（客户端请求里没带时）。  
要用「响应头里的 ID → 搜日志」必须打开回写。

**临时验证（客户端自己带 ID）：**

```bash
RID=$(cat /proc/sys/kernel/random/uuid)   # 或 uuidgen
curl -sI -H "X-Request-ID: ${RID}" http://172.16.10.114:31258/ | grep -i x-request-id
# 响应里应能看到 x-request-id
```

**长期方案：强制始终回写（推荐）**

1. 开启 EnvoyPatchPolicy（改控制器配置后重启 `envoy-gateway`）：

```yaml
# EnvoyGateway / ConfigMap 配置片段
extensionApis:
  enableEnvoyPatchPolicy: true
  enableBackend: true   # HTTPRoute 用 Backend(FQDN) 时需要；空端点仍可用 BTP 自定义 503
```

常见改法（按实际安装调整）：

```bash
kubectl -n envoy-gateway-system edit configmap envoy-gateway-config
# 在 envoy-gateway.yaml 的 extensionApis 下加上 enableEnvoyPatchPolicy / enableBackend
kubectl -n envoy-gateway-system rollout restart deploy/envoy-gateway
```

2. 应用 patch：

```bash
kubectl apply -f examples/envoypatch-echo-request-id.yaml
```

核心是设置 HCM：`always_set_request_id_in_response: true`。  
同一份 patch 还会写 **`x-trace-id`**（32 位 hex，给 Tempo 搜）。须数据面已开 OTLP tracing，否则 `%TRACE_ID%` 为空。

开启 **HTTPS** 后，patch 必须同时打到 `default/eg/http` 和 `default/eg/https`（80 / 443 各一份 HCM）。只打 http 时，https 响应里没有这两个头。改完务必 `kubectl delete` 再 `apply`。

3. 验证：

```bash
curl -sI http://172.16.10.250/ | grep -iE 'x-request-id|x-trace-id'
curl -skI https://172.16.10.250/ | grep -iE 'x-request-id|x-trace-id'
# 期望两边都有:
#   x-request-id: <uuid>
#   x-trace-id: <32位hex>
# Tempo 用 x-trace-id 搜索
```

# 用该 ID 搜访问日志
kubectl -n envoy-gateway-system logs \
  -l gateway.envoyproxy.io/owning-gateway-name=eg -c envoy --tail=200 \
  | grep '<上面的-uuid>'
```

若 Gateway listener 不叫 `http` 或不在 `default`，改 YAML 里 `name: <ns>/<gateway>/<listener>`。

---

### 7. 真实客户端 IP 透传给后端

#### 7.1 现象与判定

后端 nginx 日志里出现：

```text
10.244.215.79 - - [...] "POST /..." 200 ... "curl/7.81.0" "172.16.10.152"
└ nginx 的连接来源 = Envoy Pod IP                          └ X-Forwarded-For = 节点 IP
```

说明 **Envoy 自己收到的源地址就已经是节点 IP** —— 数据面 Service 的
`externalTrafficPolicy: Cluster` 让 kube-proxy 做了 SNAT，真实 IP 在网络层就丢了。
这种情况下网关侧任何 XFF 配置都救不回来，必须先把源地址保留到 Envoy。

#### 7.2 改哪里（两处，缺一不可）

| 层 | 配置 | 作用 |
|---|---|---|
| L4 | `EnvoyProxy.spec.provider.kubernetes.envoyService.externalTrafficPolicy: Local` | kube-proxy 不 SNAT，Envoy 看到真实客户端 IP |
| L4 | `provider.kubernetes.envoyDaemonSet`（替换 `envoyDeployment`） | Local 模式下**只有跑着 Envoy Pod 的节点才响应**，DaemonSet 保证每节点都有 |
| L7 | 后端解析 XFF（见 7.4） | nginx `$remote_addr` / Java `getRemoteAddr()` 才会变成客户端 IP |

⚠️ **数据面 Service 由 EG 托管**（`ownerReference` 指向 GatewayClass `eg`）：
`kubectl patch svc envoy-default-eg-*` 会在下一次 reconcile 被改回 EnvoyProxy 声明的值。
所以 `ensure-envoy-nodeport.sh` / `ensure-envoy-loadbalancer.sh` 只能用来临时纠正现网，
**长期生效必须改 `eg-proxy.yaml`（或 `eg-proxy-loadbalancer.yaml`）再 apply**。

⚠️ **`envoyService.patch` 会覆盖同名的结构化字段**（EG 先渲染结构化字段、再叠加 StrategicMerge）。
现网踩过：一边写 `envoyService.externalTrafficPolicy: Local`，一边在 `patch.spec` 里写 `Cluster`，
结果 Service 永远是 `Cluster`，改半天没效果。`type` 和 `externalTrafficPolicy` 都是一等字段，
**不要再用 patch 表达**；已有 patch 的直接删掉：

```bash
kubectl -n envoy-gateway-system get envoyproxy eg-proxy -o yaml | grep -A6 'patch:'
kubectl -n envoy-gateway-system patch envoyproxy eg-proxy --type json \
  -p '[{"op":"remove","path":"/spec/provider/kubernetes/envoyService/patch"}]'
```

⚠️ **固定 VIP 的前提（MetalLB 官方文档）**：annotation 请求的 IP / 池必须与 Service 匹配，
**不匹配时 Service 会一直 pending、拿不到 EXTERNAL-IP**（不是回退到自动分配）。
`eg-proxy-loadbalancer.yaml` 里固定的是 `metallb.io/loadBalancerIPs: 172.16.10.250` + `metallb.io/address-pool: lan-pool`，
与 [../metallb/ipaddresspool.yaml](../metallb/ipaddresspool.yaml) 的 `lan-pool`（只含 `172.16.10.250/32`）一致 → 现网 IP 不变。
**以后扩池或换 IP 时，三处必须同步改**：IPAddressPool、本文件 annotation、以及 `LB_IP` 环境变量（ensure/diagnose 脚本用）。

另外：MetalLB 0.11+ 起 `metallb.universe.tf/*` 前缀已废弃，仓库统一改用 `metallb.io/*`；
不要再写 `spec.loadBalancerIP`（K8s 1.24 起废弃，且与 annotation 冲突会导致 pending）。

#### 7.3 生效

```bash
# NodePort 方案用 eg-proxy.yaml；MetalLB LoadBalancer 方案用 eg-proxy-loadbalancer.yaml
kubectl apply -f eg-proxy.yaml

# 观察数据面重建（Deployment → DaemonSet 会重建 Pod，有短暂中断）
kubectl -n envoy-gateway-system get pods -l app.kubernetes.io/component=proxy -o wide -w
kubectl -n envoy-gateway-system get svc -o custom-columns=NAME:.metadata.name,TYPE:.spec.type,POLICY:.spec.externalTrafficPolicy
```

#### 7.4 后端侧解析 XFF（否则 `$remote_addr` 仍是 Envoy Pod IP）

nginx（需要 `ngx_http_realip_module`，`nginx -V 2>&1 | grep -o realip` 确认）：

```nginx
# 只信任 Envoy Pod 网段；真实 IP 会写回 $remote_addr
set_real_ip_from 10.244.0.0/16;
real_ip_header   X-Forwarded-For;
real_ip_recursive on;
```

Java / Spring Boot：

```yaml
server:
  forward-headers-strategy: framework   # 启用 ForwardedHeaderFilter，解析 X-Forwarded-For/Proto
```

`.NET` 对应 `UseForwardedHeaders`（`KnownNetworks`/`KnownProxies` 要含 Pod 网段）。

#### 7.5 切换前必须检查的影响点

1. **只有跑 Envoy Pod 的节点会响应**（Local 语义）。用 DaemonSet 就没这问题；若坚持 Deployment，副本数要 ≥ 节点数且能铺满，否则未覆盖节点的 NodePort/VIP 流量会被丢弃。
2. **MetalLB**：L2 模式下 VIP 只在「有 ready endpoint 的节点」上通告。speaker 必须与 Envoy Pod 同节点，否则 VIP 不通告 → 全站不可达。检查：
   ```bash
   kubectl -n metallb-system get pods -o wide
   kubectl -n envoy-gateway-system get pods -l app.kubernetes.io/component=proxy -o wide
   ```
3. **切换瞬间会重置已建立的长连接**：HTTP keep-alive、WebSocket，以及下面这些 TCP 路由的数据库连接。放在维护窗口做。
4. **TCP 路由不吃 XFF**：`15432`(PostgreSQL)、`6446`(MySQL Router)、`16446`、`17617` 这些是 L4 代理，
   后端看到的源地址永远是 **Envoy Pod IP**（TCP 没有 XFF 这个概念）。要真实 IP 只能端到端 PROXY protocol：
   - Envoy 侧：`ClientTrafficPolicy.spec.proxyProtocol`（见 [examples/clienttrafficpolicy-realip.yaml](examples/clienttrafficpolicy-realip.yaml)）
   - 后端侧：PostgreSQL 需 `pg_hba` 里用 `host ... proxy_protocol_v2`（PG 12+）；MySQL 侧要先确认你们的版本/Router 是否支持 PROXY protocol v2，不支持就只能靠应用层日志或 DB 连接里的自定义账号区分来源。
5. **HTTP/3（UDP 443-h3）**：客户端会重连，影响可忽略。
6. **回程可能被 CNI masquerade**：flannel 对非 Pod 网段的回程做 SNAT，客户端会看到回包来自节点 IP——这不影响 Envoy 收到真实源地址，也不影响 XFF 正确性，属正常现象。

#### 7.6 验证

```bash
# 从"第三方机器"（既不是 k8s 节点、也不是 Envoy 所在节点）发起，否则分不清是不是 SNAT
curl -s https://<你的域名>/whoami-ish-path

# 后端 nginx 日志最后一列（XFF）应变成真实客户端 IP
tail -f /var/log/nginx/access.log

# Envoy 自己的访问日志：downstream_remote_address 应为真实客户端 IP
kubectl -n envoy-gateway-system logs -l app.kubernetes.io/component=proxy -c envoy --tail=20
```

#### 7.7 回滚

`EnvoyProxy` 是数据面的唯一权威，回滚 = 恢复 CR（`rollout undo` 会被 EG 改回来）：

```bash
# 每次改 EnvoyProxy 前先备份
kubectl -n envoy-gateway-system get envoyproxy eg-proxy -o yaml > /root/eg-proxy.$(date +%F-%H%M).bak.yaml
# 回滚
kubectl apply -f /root/eg-proxy.<时间>.bak.yaml
```

只想回退某一项时按路径删/改，别整份覆盖（现网可能有本仓库没有的字段）：

```bash
# 例：去掉固定 VIP 的 annotation
kubectl -n envoy-gateway-system patch envoyproxy eg-proxy --type json \
  -p '[{"op":"remove","path":"/spec/provider/kubernetes/envoyService/annotations"}]'
```

#### 7.8 ⚠️ 改数据面模板前：先验证 EG 渲染出的 bootstrap

**踩过的坑（导致入口中断）**：给 `envoyDeployment` 加 `replicas` / `pod.topologySpreadConstraints` 后，
EG 重新渲染 Envoy 的 `--config-yaml`，渲染结果里出现**裸 `@type:`（未加引号）**——
`@` 是 YAML 保留字符，Envoy 启动即报：

```text
yaml-cpp: error at line 112, column 13: unknown token
→ 新 Pod CrashLoopBackOff；旧 Pod 因模板没变仍在正常跑，问题被掩盖，改一次模板才爆
```

同时 `node.locality.zone` 从 `$(ENVOY_SERVICE_ZONE)` 变成了写死值，说明渲染路径确实变了。
**EG v1.8.3～v1.8.6 的 release notes 里没有相关修复**，所以别指望小版本升级自动解决。

因此约定：**任何会改动 Pod 模板的 EnvoyProxy 变更（replicas / pod.* / image / envoyDaemonSet），
apply 前必须做下面的检查**：

```bash
# ① 备份 CR
kubectl -n envoy-gateway-system get envoyproxy eg-proxy -o yaml > /root/eg-proxy.$(date +%F-%H%M).bak.yaml

# ② 记录"当前模板是否合法"作为基线（下面两条都应无输出）
kubectl -n envoy-gateway-system get deploy envoy-default-eg-e41e7b31 \
  -o jsonpath='{.spec.template.spec.containers[0].args}' > /tmp/eg-args.base.txt
grep -o '@type: type' /tmp/eg-args.base.txt; grep -o 'zone: "zone-[a-z]"' /tmp/eg-args.base.txt

# ③ 改完后立刻用同样两条命令检查新模板；一旦有输出，立刻回滚 CR（见 7.7），不要等 Pod 崩

# ④ apply 时盯 rollout，别用 --wait 之外就离开终端
kubectl -n envoy-gateway-system get pods -l app.kubernetes.io/component=proxy -w
```

另外两个连带要求：

- **镜像必须是节点能拉到的 starbucket 地址**（`eg-values.yaml` 已改成 starbucket 路径）。
  现网数据面曾写死 `docker.io/envoyproxy/envoy:distroless-v1.38.0`，只在个别节点有缓存
  → Pod 一旦重调度就 `ImagePullBackOff`。同步与探测方法见 7.3。
- **临时用 `pod.nodeSelector` 把 Pod 钉在某节点只是止血手段**（依赖该节点的镜像缓存），
  镜像问题解决后务必去掉，否则该节点故障 = 入口全断。

#### 7.9 数据面多副本化：零中断分步升级（现网实操流程）

目标：`单 Pod 钉在 n1` → `3 副本铺满 n1/n2/n3 + Local + 固定 VIP + starbucket 镜像`，全程不中断入口。

**为什么可以零中断**：EG 生成的 Deployment 默认 `RollingUpdate`，`replicas=1~3` 时
`maxUnavailable` 向下取整为 **0**、`maxSurge` 为 1 → **新 Pod Ready 之前旧 Pod 不会被删**。
所以最坏情况是"滚动卡住、旧 Pod 继续服务"，不是断流。前提：**别手动 delete 现存的 Ready Pod**。

```bash
NS=envoy-gateway-system; DEP=envoy-default-eg-e41e7b31

# ---- 阶段 0：基线与备份 ----
kubectl -n $NS get envoyproxy eg-proxy -o yaml > /root/eg-proxy.GOLDEN.$(date +%F-%H%M).yaml
kubectl -n $NS get deploy $DEP -o jsonpath='{.spec.template.spec.containers[0].args}' > /tmp/base-args.txt
grep -c '@type: type' /tmp/base-args.txt          # 期望 0（当前模板合法，作为比对基线）
kubectl -n $NS get pods -l app.kubernetes.io/component=proxy -o wide
for p in 443 15432 6446 16446 17617; do nc -zv 172.16.10.250 $p; done

# 校验函数与回滚函数（后面每步都用）
chk(){ kubectl -n $NS get deploy $DEP -o jsonpath='{.spec.template.spec.containers[0].args}' \
        | grep -c '@type: type'; }               # 必须输出 0
rb(){  kubectl apply -f /root/eg-proxy.GOLDEN.*.yaml; }

# ---- 阶段 1：先让 n2/n3 有这个镜像（不动 CR，零风险）----
kubectl get nodes -o jsonpath='{.items[0].status.nodeInfo.containerRuntimeVersion}{"\n"}'
for h in 172.16.10.152 172.16.10.153 172.16.10.158; do
  echo -n "$h : "; ssh root@$h 'crictl images 2>/dev/null | grep -c "envoy.*distroless-v1.38.0"'
done
# 缺的节点二选一：
#   A 推荐：把镜像推到 starbucket（见 7.3 探测），阶段 2 再把 CR image 换成 starbucket 地址
#   B 应急：从有缓存的节点离线搬
ssh root@172.16.10.152 'sudo ctr -n k8s.io images export /tmp/envoy.tar docker.io/envoyproxy/envoy:distroless-v1.38.0'
scp root@172.16.10.152:/tmp/envoy.tar /tmp/
for h in 172.16.10.153 172.16.10.158; do
  scp /tmp/envoy.tar root@$h:/tmp/ && ssh root@$h 'sudo ctr -n k8s.io images import /tmp/envoy.tar && crictl images | grep -c "envoy.*distroless-v1.38.0"'
done

# ---- 阶段 2：一次只改一个字段 ----
# ① 去 nodeSelector（模板变更 → 滚动；旧 Pod 会保留到新 Pod Ready）
kubectl -n $NS patch envoyproxy eg-proxy --type json \
  -p '[{"op":"remove","path":"/spec/provider/kubernetes/envoyDeployment/pod/nodeSelector"}]'
chk                                    # 非 0 立即 rb
kubectl -n $NS get pods -l app.kubernetes.io/component=proxy -o wide -w
# 期望：新 Pod Running（可能仍在 n1），旧 Pod 随后被替换；期间 nc 443 持续通

# ② 扩副本 1 → 3
kubectl -n $NS patch envoyproxy eg-proxy --type merge \
  -p '{"spec":{"provider":{"kubernetes":{"envoyDeployment":{"replicas":3}}}}}'
chk
kubectl -n $NS get pods -l app.kubernetes.io/component=proxy -o wide   # 3 个，尽量分 3 节点
kubectl -n $NS get endpointslice -l kubernetes.io/service-name=$DEP    # endpoints 应含 3 个 IP

# ③ 加打散（若 ② 后 Pod 没铺满节点才需要）
kubectl -n $NS patch envoyproxy eg-proxy --type merge -p '{
 "spec":{"provider":{"kubernetes":{"envoyDeployment":{"pod":{"topologySpreadConstraints":[
   {"maxSkew":1,"topologyKey":"kubernetes.io/hostname","whenUnsatisfiable":"ScheduleAnyway",
    "labelSelector":{"matchLabels":{"gateway.envoyproxy.io/owning-gateway-name":"eg"}}}]}}}}}'
chk
kubectl -n $NS get pods -l app.kubernetes.io/component=proxy -o wide

# ④ 镜像切到 starbucket（长期正解；单独一步，回滚干净）
kubectl -n $NS patch envoyproxy eg-proxy --type merge -p '{
 "spec":{"provider":{"kubernetes":{"envoyDeployment":{"container":{
   "image":"registry.cn-global.starbucket.com.cn/starbucket/docker.io/envoyproxy/envoy:distroless-v1.38.0"}}}}}}'
chk
kubectl -n $NS rollout status deploy $DEP --timeout=300s

# ⑤ Service 侧收口（不改 Pod 模板，因此不滚动）：删 patch、结构化字段、新前缀 annotation
kubectl -n $NS patch envoyproxy eg-proxy --type json -p '[
  {"op":"remove","path":"/spec/provider/kubernetes/envoyService/patch"},
  {"op":"replace","path":"/spec/provider/kubernetes/envoyService","value":{
     "type":"LoadBalancer","externalTrafficPolicy":"Local",
     "annotations":{"metallb.io/loadBalancerIPs":"172.16.10.250","metallb.io/address-pool":"lan-pool"}}}]'
kubectl -n $NS get svc $DEP -o jsonpath='{"policy="}{.spec.externalTrafficPolicy}{"  ip="}{.status.loadBalancer.ingress[0].ip}{"\n"}'

# ⑥ 加 PDB + 日志级别（⑥ 会滚动一次，放最后）
kubectl apply -f - <<'EOF'
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata: {name: envoy-default-eg, namespace: envoy-gateway-system}
spec:
  minAvailable: 1
  selector:
    matchLabels:
      app.kubernetes.io/component: proxy
      app.kubernetes.io/managed-by: envoy-gateway
      gateway.envoyproxy.io/owning-gateway-name: eg
      gateway.envoyproxy.io/owning-gateway-namespace: default
EOF
kubectl -n $NS patch envoyproxy eg-proxy --type merge \
  -p '{"spec":{"logging":{"level":{"default":"warn"}}}}'
chk; kubectl -n $NS rollout status deploy $DEP --timeout=300s
```

**每步之间的入口验证**（滚动期间持续跑，确认没断）：

```bash
while true; do
  printf '%s ' "$(date +%T)"
  for p in 443 15432 6446; do nc -z -w2 172.16.10.250 $p >/dev/null && printf "%s=OK " "$p" || printf "%s=FAIL " "$p"; done
  echo
done
```

**多副本后的必测项（超融合环境特有）**：MetalLB L2 会让**多个节点同时用不同 MAC 应答同一个 VIP**。
部分超融合/交换机的"端口安全 / MAC 限制 / ARP 防护"会丢包，表现为**时好时坏**。

```bash
# 从第三方机器连续访问，并逐个杀 Pod 验证 VIP 是否仍可达
kubectl -n $NS delete pod <某个 envoy pod>
curl -skI --resolve <域名>:443:172.16.10.250 https://<域名>/ | head -1
```

若出现丢包，解法是改用 **MetalLB BGP 模式**，或在超融合侧放开该虚拟端口的 MAC/ARP 学习限制。
