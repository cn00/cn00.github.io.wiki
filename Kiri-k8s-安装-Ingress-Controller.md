# 本地 Kiri k8s 安装 Ingress Controller 并暴露到宿主机 80

的目标：在 `kiri k8s`（单节点 k3s，context 为 `kiri`）中安装 `ingress-nginx`，并从宿主机 `http://localhost:80` / `http://127.0.0.1:80` 访问集群里的 Ingress。

## 关键结论

- K3s 启动参数带了 `--disable traefik`，所以默认没有 Ingress Controller。
- `ingress-nginx` 用 `LoadBalancer` Service 暴露，Kiri 会尝试把 LoadBalancer 端口发布到宿主机 `localhost`。
- 但在本机 macOS 上，Kiri 发布 `127.0.0.1:80` 会报 `Permission denied (os error 13)`；普通用户不能直接绑定环回口的低端口。
- 因此采用：
  1. 把 Kiri 自带的域名路由从 80 迁到 8081，让出宿主机 80；
  2. 用 launchd 启动一个用户态 TCP 代理，监听 `0.0.0.0:80` 和 `[::]:80`；
  3. 普通流量转发到 `127.0.0.1:8080`（`kiri-k8s` 容器的 `8080 -> 80` 映射，最终到 ingress-nginx）；
  4. `*.kiri.local` / `*.kiri.localhost` 流量仍转发到 `127.0.0.1:8081`，保留 Kiri 原有域名行为。

## 前置条件检查

```bash
kubectl config current-context                         # 应为 kiri
kubectl get nodes -o wide
docker inspect kiri-k8s --format '{{json .HostConfig.PortBindings}}' | grep -q '8080' \
  && echo "8080->80 mapping OK" || echo "缺少 8080->80 映射，请检查 kiri-k8s 容器"
```

> 本笔记假设 `kiri-k8s` 容器已有 `8080/tcp -> 80/tcp` 映射。若没有，需要先为该容器补上映射，或把下文代理脚本里的 `INGRESS` 目标改成其他可达的 Ingress 地址。

## 一键脚本（可重复执行）

```bash
set -euo pipefail

# ---------- 1. 安装 ingress-nginx ----------
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx >/dev/null 2>&1 || true
helm repo update ingress-nginx >/dev/null

helm upgrade --install ingress-nginx ingress-nginx/ingress-nginx \
  --namespace ingress-nginx \
  --create-namespace \
  --version 4.15.1 \
  --set controller.service.type=LoadBalancer \
  --set controller.service.enableHttps=false \
  --wait \
  --timeout 5m

# ---------- 2. 把 Kiri 域名路由 HTTP 从 80 迁到 8081 ----------
sock="$HOME/.kiri/run/docker.sock"
cur_http_port=$(curl -sS --unix-socket "$sock" http://localhost/kiri/domains \
  | python3 -c 'import sys,json; print(json.load(sys.stdin)["http"]["port"])')

if [ "$cur_http_port" != "8081" ]; then
  curl -sS -X POST --unix-socket "$sock" \
    -H 'Content-Type: application/json' \
    -d '{"http":8081,"https":443}' \
    http://localhost/kiri/domains
fi

# ---------- 3. 写入 80 端口代理脚本 ----------
mkdir -p "$HOME/.kiri/logs"

cat > "$HOME/.kiri/ingress-80-proxy.py" <<'PY'
import select
import socket
import socketserver
import threading

INGRESS = ("127.0.0.1", 8080)
KIRI_DOMAINS = ("127.0.0.1", 8081)


def is_kiri_domain(host):
    host = host.strip().lower().rstrip(".")
    if ":" in host and not host.startswith("["):
        host = host.rsplit(":", 1)[0]
    return host == "kiri.local" or host.endswith(".kiri.local") or host.endswith(".kiri.localhost")


def choose_target(conn):
    try:
        conn.settimeout(0.5)
        data = conn.recv(16384, socket.MSG_PEEK)
        head = data.split(b"\r\n\r\n", 1)[0].decode("latin-1", "ignore")
        for line in head.split("\r\n"):
            if line[:5].lower() == "host:":
                return KIRI_DOMAINS if is_kiri_domain(line[5:]) else INGRESS
    except OSError:
        pass
    finally:
        conn.settimeout(None)
    return INGRESS


def pipe(client, upstream):
    try:
        while True:
            readable, _, _ = select.select([client, upstream], [], [])
            for sock in readable:
                data = sock.recv(65536)
                if not data:
                    return
                (upstream if sock is client else client).sendall(data)
    except OSError:
        pass
    finally:
        for sock in (client, upstream):
            try:
                sock.shutdown(socket.SHUT_RDWR)
            except OSError:
                pass
            sock.close()


class Handler(socketserver.BaseRequestHandler):
    def handle(self):
        target = choose_target(self.request)
        try:
            upstream = socket.create_connection(target, timeout=5)
        except OSError:
            self.request.close()
            return
        pipe(self.request, upstream)


class Server(socketserver.ThreadingTCPServer):
    allow_reuse_address = True
    daemon_threads = True


class ServerIPv6(Server):
    address_family = socket.AF_INET6

    def server_bind(self):
        self.socket.setsockopt(socket.IPPROTO_IPV6, socket.IPV6_V6ONLY, 1)
        super().server_bind()


def main():
    servers = [Server(("0.0.0.0", 80), Handler), ServerIPv6(("::", 80), Handler)]
    for server in servers[1:]:
        threading.Thread(target=server.serve_forever, daemon=True).start()
    servers[0].serve_forever()


if __name__ == "__main__":
    main()
PY

# ---------- 4. 写入 launchd 配置 ----------
cat > "$HOME/Library/LaunchAgents/dev.kiri.ingress80.plist" <<PLIST
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>dev.kiri.ingress80</string>
    <key>ProgramArguments</key>
    <array>
        <string>/usr/bin/python3</string>
        <string>$HOME/.kiri/ingress-80-proxy.py</string>
    </array>
    <key>RunAtLoad</key>
    <true/>
    <key>KeepAlive</key>
    <true/>
    <key>StandardOutPath</key>
    <string>$HOME/.kiri/logs/ingress-80-proxy.log</string>
    <key>StandardErrorPath</key>
    <string>$HOME/.kiri/logs/ingress-80-proxy.err.log</string>
</dict>
</plist>
PLIST

# ---------- 5. 重启代理服务 ----------
uid=$(id -u)
label="dev.kiri.ingress80"
launchctl print "gui/$uid/$label" >/dev/null 2>&1 && launchctl bootout "gui/$uid/$label" || true
launchctl bootstrap "gui/$uid" "$HOME/Library/LaunchAgents/$label.plist"
launchctl enable "gui/$uid/$label"
launchctl kickstart -k "gui/$uid/$label"

# ---------- 6. 验证 ----------
kubectl -n ingress-nginx get svc ingress-nginx-controller
curl -sS -i --max-time 5 http://127.0.0.1:80/ | head -12
```

## 使用示例

创建 Ingress 时指定 `ingressClassName: nginx`：

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: headlamp
  namespace: kube-system
spec:
  ingressClassName: nginx
  rules:
    - host: headlamp.localhost
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: headlamp
                port:
                  number: 80
```

访问：

```bash
curl -H 'Host: headlamp.localhost' http://localhost:80/
```

## 冒烟测试记录

曾用现成的 `kube-system/headlamp` 服务做验证：

```bash
kubectl create ingress headlamp-smoke -n kube-system \
  --class=nginx \
  --rule=headlamp.local/=headlamp:80

# 等控制器 reload 几秒后
curl -sS -i -H 'Host: headlamp.local' http://127.0.0.1:80/ | head
# 期望：HTTP/1.1 200 OK

kubectl -n kube-system delete ingress headlamp-smoke --ignore-not-found
```

## 回滚 / 清理

```bash
uid=$(id -u)
label="dev.kiri.ingress80"

# 停止代理
launchctl bootout "gui/$uid/$label" 2>/dev/null || true
rm -f "$HOME/Library/LaunchAgents/$label.plist"
rm -f "$HOME/.kiri/ingress-80-proxy.py"

# 卸载 ingress-nginx
helm -n ingress-nginx uninstall ingress-nginx
kubectl delete namespace ingress-nginx --ignore-not-found

# 恢复 Kiri 域名路由到 80
curl -sS -X POST --unix-socket "$HOME/.kiri/run/docker.sock" \
  -H 'Content-Type: application/json' \
  -d '{"http":80,"https":443}' \
  http://localhost/kiri/domains
```

> 回滚后宿主机 80 会重新变成 Kiri 域名路由页面，Ingress 不再从 80 暴露。

## 排错

```bash
# 代理是否运行
launchctl print "gui/$(id -u)/dev.kiri.ingress80" | head

# 代理日志
tail -f "$HOME/.kiri/logs/ingress-80-proxy.err.log"

# Ingress Controller 日志
kubectl -n ingress-nginx logs deploy/ingress-nginx-controller --tail=50

# Kiri 域名路由当前端口
curl -sS --unix-socket "$HOME/.kiri/run/docker.sock" http://localhost/kiri/domains
```
