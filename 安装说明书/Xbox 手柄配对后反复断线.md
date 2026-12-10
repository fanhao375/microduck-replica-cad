# Xbox 手柄配对后反复断线

本记录来自一台 Microduck 飞特版实机，使用 Radxa ZERO 3W、Armbian（Debian Trixie，内核 `6.1.115-vendor-rk35xx`）、BlueZ `5.82` 和 Studio `2026.12.8`。手柄在扫描中显示为 `Xbox Wireless Controller`。

## 识别故障

Studio 提示「配上了，但没连上」，`padd` 等不到输入设备。手柄反复连接、断开，`bluetoothd` 同时报出 HID 信息和报告描述符读取失败。此类 HID 报错可能出现在多种故障中，先在鸭子的 SSH 终端抓一次断开原因：

```bash
bluetoothctl --version
grep -nE '^[[:space:]]*Privacy[[:space:]]*=' /etc/bluetooth/main.conf
sudo timeout 50s btmon | grep --line-buffered -Ei \
  'Encryption Change|PIN or Key Missing|Authentication Failure|Disconnect Complete|Reason:'
```

在抓包窗口内复现断开。本机循环中反复出现以下顺序：

```text
HCI Event: Encryption Change
    Status: PIN or Key Missing (0x06)
HCI Event: Disconnect Complete
    Reason: Authentication Failure (0x05)
```

这组日志定位到蓝牙重连的密钥验证阶段。下面的流程用于上述症状和环境。

## 在终端重新建立绑定

### 1. 备份蓝牙配置并重启

退出运动模型并放稳机器人，关闭手机上的 Microduck App。在鸭子的 SSH 提示符下执行：

```bash
sudo cp -an /etc/bluetooth/main.conf /etc/bluetooth/main.conf.before-xbox
sudo nano /etc/bluetooth/main.conf
```

在已有的 `[General]` 下方加上 `Privacy = device`。如果已经有生效的 `Privacy` 行，就修改原行。文件开头示例如下：

```ini
[General]
Privacy = device
```

按 **Ctrl+O**，看到待保存路径 `/etc/bluetooth/main.conf` 后按 **回车**，再按 **Ctrl+X** 退出。回到 SSH 提示符执行：

```bash
grep -nE '^[[:space:]]*Privacy[[:space:]]*=' /etc/bluetooth/main.conf
```

确认只显示一条 `Privacy = device` 后，执行 `sudo reboot`。SSH 暂时断开是正常现象。等主板启动后再重新登录。

### 2. 暂停 btd 并清理指定手柄的旧绑定

在鸭子的 SSH 提示符执行以下命令。先让 Xbox 手柄保持关机，暂时退出 Studio 的配对向导。

```bash
sudo systemctl stop btd.service
sudo bluetoothctl
```

看到 `[bluetoothctl]>` 后，单独输入 `power off`，等到 `Powered: no` 或 `PowerState: off`。再单独输入 `power on`，等几秒，输入 `show`。确认看到 **`Powered: yes`**，再逐行输入：

```text
agent on
default-agent
devices
```

若 `agent on` 提示 `Agent is already registered`，继续执行 `default-agent` 即可。若 `devices` 还列出 `Xbox Wireless Controller`，记下该行的地址，用 `remove <手柄地址>` 清除这一只手柄的旧绑定。命令里的尖括号和文字都要换成终端列出的地址。

等待 `Device has been removed` 再继续。如果返回 `org.bluez.Error.NotReady`，先用 `show` 检查适配器。若仍是 `Powered: no`，重新执行 `power on` 并确认成功后再删除。如果设备列表本来就没有这只手柄，可以直接扫描。

### 3. 扫描手柄并用 connect 建立新绑定

短按 Xbox 键唤醒，按住 USB 接口旁的小 **Sync** 键，直到 Xbox 灯**快速闪烁**。在 `bluetoothctl` 输入 `scan on`，等待形如 `[NEW] Device … Xbox Wireless Controller` 的行。如果终端刷出其他设备，只记录 Xbox 的地址。找到后输入 `scan off`。趁手柄仍在快闪，输入：

```text
connect <本次扫描的手柄地址>
```

这次由 `connect` 发起绑定，跳过 `pair`。若出现 `Accept pairing (yes/no)`，输入 `yes`。如果手柄在执行 `connect` 前已经不再快闪，重新按住 Sync 让它进入快闪模式。

等连接建立后，使用本次扫描的同一地址执行：

```text
trust <本次扫描的手柄地址>
info <本次扫描的手柄地址>
```

在 `info` 输出里检查 `Paired`、`Bonded`、`Trusted`、`Connected` 是否都是 `yes`。如果 `connect` 失败，记录它的原始错误和 `info` 状态，再按下一节恢复 `btd`。

### 4. 恢复 btd 并验证输入和重连

输入 `quit` 回到 SSH 提示符，然后执行以下命令。配对成功或失败，测试结束后都执行这一步。

```bash
sudo systemctl start btd.service
systemctl is-active btd.service
```

预期服务状态为 `active`。保持运动模型关闭，打开 Studio 手柄页，按一下 A 键、轻推摇杆，查看页面是否收到输入。最后关掉手柄，再短按 Xbox 键唤醒。自动重连测试无需按 Sync，也无需在 Studio 再点配对。重连后，回到手柄页再次确认输入。

## 实测结果和适用范围

修复后，终端同时显示 `Paired: yes`、`Bonded: yes`、`Trusted: yes`、`Connected: yes`，并读到 HID 服务与手柄电量。实机操作者确认故障解决。本次同时调整了蓝牙隐私设置、适配器状态和绑定流程，各项的独立效果未分别验证。若这次修改影响其他蓝牙设备，可用备份恢复原配置并重启。

参考 [Microduck 上游 ZERO 3W 手柄绑定实测](https://github.com/pollen-robotics/microduck/blob/main/docs/project/pad-minimal-pairing.md)。
