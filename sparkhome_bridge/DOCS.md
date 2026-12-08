# SparkHome Bridge

SparkHome Bridge 将本地 Home Assistant 安全接入 SparkHome 云端中继，配合 SparkHome App 实现免公网 IP 的远程访问与控制。

## 快速配置

1. 安装完成后，切换到本加载项的 **配置** 标签页。
2. 确认 `api_origin` 为 SparkHome 服务地址（默认 `https://sparkhome.cn`，填写纯 Origin，不要带路径或查询参数）。
3. 保持网络端口 `8124/tcp -> 8124` 开启（仅用于首次在局域网内扫码激活）。
4. 切换到 **信息** 标签页，建议开启 **开机启动** 与 **看门狗**，然后点击 **启动**。
5. 在手机与 Home Assistant 处于同一局域网时，打开 SparkHome App 扫描远程访问开通二维码即可完成绑定。

## 安全说明

- Bridge 仅保存自身的中继通道凭据（持久化于 `/data/firefly-bridge.json`），不保存任何 Home Assistant 账号密码或访问令牌。
- 仅放行设备状态查询、控制、配置同步与能耗统计等白名单 WebSocket 指令。
