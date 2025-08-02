# Geth

## --- 操作前：请先用此命令确认您的新硬盘名称，并替换下面脚本中的 /dev/vdb ---
```bash
sudo lsblk
```
## 1. 为硬盘创建一个占满全部空间的 GPT 分区
```bash
sudo parted /dev/vdb --script -- mklabel gpt mkpart primary ext4 0% 100%
```
## 2. 在新分区 /dev/vdb1 上格式化为 ext4 文件系统
```bash
sudo mkfs.ext4 /dev/vdb1
```

## 3. 创建用于挂载的目录 /data
```bash
sudo mkdir -p /data

```
## 4. 将新分区挂载到 /data 目录
```bash
sudo mount /dev/vdb1 /data
```
## 5. 备份 fstab 文件以防万一
```bash
sudo cp /etc/fstab /etc/fstab.bak
```
## 6. 设置开机自动挂载 (使用 UUID 最为稳定可靠)
```bash
UUID=$(sudo blkid -s UUID -o value /dev/vdb1) && echo "UUID=$UUID /data ext4 defaults 0 2" | sudo tee -a /etc/fstab
```
## --- 操作后：再次检查，确认 /dev/vdb1 已成功挂载到 /data ---
```bash
sudo lsblk
```

```bash
# 为执行层和共识层创建数据目录
mkdir -p /data/ethereum/execution
mkdir -p /data/ethereum/consensus

# 生成让两个客户端安全通信用的 JWT 密钥
openssl rand -hex 32 > /data/ethereum/jwt.hex
```


```bash
# 使用 nano 编辑器创建 docker-compose.yml 文件
nano docker-compose.yml
```



```bash
services:
  geth:
    image: ethereum/client-go:stable
    container_name: geth
    network_mode: host
    restart: unless-stopped
    ports:
      - 30303:30303
      - 30303:30303/udp
      - 8545:8545
      - 8546:8546
      - 8551:8551
    volumes:
      - /data/ethereum/execution:/data
      - /data/ethereum/jwt.hex:/data/jwt.hex
    command:
      - --sepolia
      - --http
      - --http.api=eth,net,web3
      - --http.addr=0.0.0.0
      - --authrpc.addr=0.0.0.0
      - --authrpc.vhosts=*
      - --authrpc.jwtsecret=/data/jwt.hex
      - --authrpc.port=8551
      - --syncmode=snap
      - --datadir=/data
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"

  prysm:
    image: gcr.io/prysmaticlabs/prysm/beacon-chain
    container_name: prysm
    network_mode: host
    restart: unless-stopped
    volumes:
      - /data/ethereum/consensus:/data
      - /data/ethereum/jwt.hex:/data/jwt.hex
    depends_on:
      - geth
    ports:
      - 4000:4000
      - 3500:3500
    command:
      - --sepolia
      - --accept-terms-of-use
      - --datadir=/data
      - --disable-monitoring
      - --rpc-host=0.0.0.0
      - --execution-endpoint=http://127.0.0.1:8551
      - --jwt-secret=/data/jwt.hex
      - --rpc-port=4000
      - --grpc-gateway-corsdomain=*
      - --grpc-gateway-host=0.0.0.0
      - --grpc-gateway-port=3500
      - --min-sync-peers=3
      - --checkpoint-sync-url=https://checkpoint-sync.sepolia.ethpandaops.io
      - --genesis-beacon-api-url=https://checkpoint-sync.sepolia.ethpandaops.io
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"
```


```bash
# 允许 P2P 通信端口 (TCP 和 UDP)
sudo ufw allow 30303


# 刪除旧的、不安全的规则
sudo ufw delete allow 22/tcp

# 启用防火墙
sudo ufw enable
```


```bash
# 向 Geth 的 RPC 端口发送查询同步状态的请求
curl -X POST -H "Content-Type: application/json" --data '{"jsonrpc":"2.0","method":"eth_syncing","params":[],"id":1}' http://localhost:8545


# 查询 Prysm 节点的同步状态
curl http://localhost:3500/eth/v1/node/syncing
```

