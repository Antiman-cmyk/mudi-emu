# 待办

来自 2026-11-15 的一次探测，当时没有改仓库；2026-12-24 从聊天记录里整理出来，之后没有重新验证。做完一条删一条，
确认过的事实移到 `docs/gl-behaviour.md` 或 `docs/limits.md`，并写明依据。

## 1. `up --web`：在 GL 真正的后台里测 MudiModem 页面
已经手动跑通：真实的 challenge → login → sid，未登录的调用被拒绝，`modem.get_band_config` 等走完 nginx → fcgiwrap →
`glc`。试了 57 个 `/rpc` 调用：40 个有结果，10 个是方法名猜错，7 个 HTTP 500（缺 `system`、`network` 对象，因为没起
procd / netifd；补上后没有重测）。在 `mudi-emu up` 的命令里（`$R` = `$MUDI_EMU_ROOT`）依次：

1. `/dev/console`：开一个伪终端并链接过去，否则 `gl-ngx-session` 在 `tcgetattr` 处崩溃。
2. 写 `$R/tmp/resolv.conf`（和 `$R/etc/resolv.conf`），内容 `nameserver 127.0.0.1`。
3. `chroot $R /bin/sh /etc/uci-defaults/80_nginx-oui`；宿主机没有 IPv6 时，删掉 `gl.conf` 里 `listen [::]` 的行。
4. 建 `$R/var/log/nginx`、`$R/var/lib/nginx`、`$R/var/run`。
5. 把 `/www/cgi-bin/glc` 换成包装脚本：`CONTENT_LENGTH` 小于 8192 时改成 8192，再执行原程序（原因见
   `docs/gl-behaviour.md`）。
6. `chroot $R /bin/busybox passwd root` 设一个测试密码。
7. `unshare -n` 进私有网络命名空间，拉起 `lo`，然后依次启动 `eco /usr/sbin/gl-ngx-session`、
   `fcgiwrap -c 4 -s unix:/var/run/fcgiwrap.socket`、`nginx -c /etc/nginx/nginx.conf -g "daemon off;"`。
8. 登录：`hash = sha256("root:" + openssl passwd -<alg> -salt <salt> <密码> + ":" + nonce)`。

## 2. 网络层模式：复现 5G 抖动时 OpenClash 规则失效
**已经知道的：**
- `modem_cpu` 每掉线再连上一次，触发 2 次 `fw4 reload`（实测；GL 的 `/etc/hotplug.d/iface/20-firewall` 对每个 ifup /
  ifdown 都 reload，不看接口属不属于防火墙区域）。
- 高通的 `/lib/netifd/rmnet.script` 在 v4、v6 的建立和拆除里还各有一次显式 reload（读脚本得出）。按此推算，v4 + v6 掉一次
  约 8 次 reload。
- GL 镜像的 fw4 每次 reload 都执行脚本类 include。OpenClash（当天的上游 master）注册的 include 是
  `/etc/init.d/openclash reload "firewall"`：先 `sleep 5`，再重建全部规则，不去抖，5 分钟内满 10 次后跳过。它的规则在
  `inet fw4` 表里，会被 fw4 reload 清掉。
- **推断，没有实测**：两次掉线就会超过 10 次上限，之后规则被清掉而没人重建，代理可能失效最长 5 分钟。

**怎么搭：** 同样先做 §1 的第 1、2 步；私有网络命名空间里用 veth 假造 `rmnet_data0` 和 `lan0`；`modem_cpu` 配成普通静态接口；
起 `/sbin/procd` 和 `/sbin/netifd`；用 `ubus call network.interface.modem_cpu up|down` 制造抖动；把 `/sbin/fw4` 换成先记日志
再执行原程序的包装脚本来计数。

**卡住的地方：** 真正的 `rmnet.script` 会挂在 `backhaulCommonConfig.sh switch_bh`（猜测是缺 QCMAP 守护进程）；云端沙箱的内核没有
nftables，include 没有真正执行过；OpenClash 本体还没装进来试。

**还缺：** 真机抖动时的日志（`logread | grep -E "firewall|netifd|rmnet|QCMAP|cellular|kmwan"`，连同 `/tmp/openclash.log`）。

**修复方向：** 先做 OpenClash 侧的去抖（连续触发只执行最后一次），它不依赖 GL 的文件；或者改 GL 的 `20-firewall`。

## 3. 其他
- **QMI（拨号、流量、SIM 热插拔）**：所有 QMI 客户端都停在创建 QRTR 套接字这一步（errno 97，内核没有 `CONFIG_QRTR`）。
  `docs/limits.md` 说这部分只有真机能回答，其实在带 `qrtr` 模块的内核上，也许能用一个进程冒充 QMI 服务；没有验证过。
- **模组模型的缺口**：GL 的程序里有 148 种 AT 命令写法，48 种没有模型（PIN、短信、`COPS` 选网和扫网、`CGDCONT` / `QICSGP`
  写入、`CSIM`、`QLTS`、`QSCAN` 等）。按需要补。
- procd、rpcd、logd、netifd 都能在 `up` 里启动；`netmgrd`、QCMAP、`ql_ril_service` 直接退出。
