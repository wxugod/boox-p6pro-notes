# 文石 P6 Pro 小彩马｜免 Root 通话与短信实测

2026-12-23 · 国行小彩马 `P6ProC` · Android 13 · 固件 `2026-12-08_21-40_4.3.1-rel_1208_89ae01bdd`

**这台设备可以用 SIM 卡拨出电话。来电时，下拉通知栏能看到接听按钮。** 亮屏时仍不会自动弹出接听界面。短信应用已能打开，实际收发和验证码尚未验证。

本次保留了文石原生电话和短信应用，未 Root、未刷机、未重启。Windows 端通过 USB ADB 操作，设备端身份为普通 shell（UID 2000）。下文把实测操作写成等价的 ADB 命令，方便以后复查。

## 实测结果

| 项目 | 结果 | 验证依据 |
| --- | --- | --- |
| 拨出电话 | 通过 | 机主确认可正常拨出 |
| 接听入口 | 通过 | 最初来电被丢弃，调整后出现来电通知和接听按钮 |
| 来电接通及双向语音 | 待验证 | 观察到振铃状态，未验证接听后的双向声音 |
| 亮屏横幅或全屏接听 | 未解决 | 已开启系统横幅，复测仍需下拉通知栏 |
| 来电铃声 | 待验证 | 保留静音，测试时铃声音量为零 |
| 短信 | 部分验证 | 服务确认开启，收件箱可打开，未实测收发 |
| 桌面入口 | 通过 | 「电话」「短信」图标均已显示，分别能打开原生应用 |
| 重启及系统升级 | 待验证 | 只验证了断开调试连接后重新连接时开关仍为 1 |

## 一、先确认机型并记录原值

使用 [Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools)。在设备上启用 USB 调试，仅允许自己信任的电脑。只连接一台目标设备，在 PowerShell 里运行以下命令。若在工具目录运行且未配置 PATH，可将 `adb` 改为 `.\adb.exe`。

```powershell
adb get-state
adb shell getprop ro.product.model
adb shell getprop ro.build.display.id
adb shell id -u
adb shell settings get global onyx_telephony_calling_enabled
adb shell settings get global onyx_telephony_sms_enabled
adb shell telecom get-default-dialer
adb shell telecom get-system-dialer
adb shell settings get global heads_up_notifications_enabled
```

这台机器的两个通信设置原值均为 `null`，全局设置列表中没有相应条目。默认和系统拨号器均为 `org.codeaurora.dialer`，横幅开关原值为 `0`。其他设备应单独记录自己的初始值。

> **仅适用于页首完整构建号。** 下文的 60 和 33 是该构建的服务接口编号。其他版本可能将同一编号分配给不同功能。即使同为 4.3.1，完整构建号不同也请停在只读检查。不要在通话中修改配置。

## 二、开启服务并核对来电入口

在本次构建中，`ITelecomService.enableTelephonyCallingFeature` 对应 60，`ISms.enableTelephonySmsFeature` 对应 33。以下包含写入操作。执行前确认 SIM 卡具备语音和短信服务。

```powershell
$deviceModel = adb shell getprop ro.product.model
$buildId = adb shell getprop ro.build.display.id
if ($deviceModel -ne 'P6ProC' -or $buildId -ne '2026-12-08_21-40_4.3.1-rel_1208_89ae01bdd') {
    throw 'Device or build mismatch. Stopped before making changes.'
}
adb shell settings put global onyx_telephony_calling_enabled 1
adb shell settings put global onyx_telephony_sms_enabled 1
adb shell service call telecom 60 i32 1
adb shell service call isms 33 i32 1
```

读回两个值为 `1` 只能确认写入成功。这次还看到了电话服务返回 `callsStatus true`、短信服务返回 `enable true`。最后仍需分别用真实电话和普通短信验证。若出现权限拒绝或服务异常，先停止并复查版本。

### 能拨出，别人打来却毫无反应

这台设备先收到了来电信号，随后系统记录了 `addNewIncomingCall Disable , callsEnabled true`。此时检查默认拨号器。**仅当仍是这台机器的原生拨号器时**，本次用下面的方法调整 Telecom 的默认拨号器覆盖值。

```powershell
if ((adb shell getprop ro.product.model) -ne 'P6ProC' -or
    (adb shell getprop ro.build.display.id) -ne '2026-12-08_21-40_4.3.1-rel_1208_89ae01bdd' -or
    (adb shell telecom get-default-dialer) -ne 'org.codeaurora.dialer') {
    throw 'Check the device, build and current dialer first.'
}
adb shell telecom set-default-dialer com.google.android.dialer
adb shell telecom get-default-dialer
adb shell telecom get-system-dialer
adb shell "dumpsys role | grep -A 1 'name=android.app.role.DIALER'"
adb shell cmd package query-services --brief -a android.telecom.InCallService
```

本机没有安装 Google 电话。调整后，第一项查询返回 `com.google.android.dialer`，系统拨号器、Android 电话角色和接听服务仍由 `org.codeaurora.dialer` 提供。**复测时来电已进入振铃状态，接听按钮出现在通知栏。** 如果原生接听服务消失或拨号异常，恢复原拨号器。不同设备对未安装的包名可能有不同处理方式。

## 三、恢复桌面上的「电话」和「短信」

文石桌面隐藏了两个原生应用。先用以下命令检查目标应用是否存在。

```powershell
adb shell pm path org.codeaurora.dialer
adb shell pm path com.android.mms
```

从 [boox-shortcuts-fix v1.0.0](https://github.com/dynamicfire/boox-shortcuts-fix/releases/tag/v1.0.0) 下载下表两个快捷方式即可。它们分别打开原生拨号主页和短信会话列表，不负责启用通信服务。未安装第三方拨号器。

| 文件 | 本次核验的 SHA-256 |
| --- | --- |
| `boox-phone.apk` | `a609d4ef70bd620013ff73434e771e491bed5e53175336ae77320699e97c8efb` |
| `boox-sms.apk` | `21fca768b2b9cbe880fd0d52ac2e0ec89f399daecefc2e56cbbfba39bd777d01` |

在下载目录中运行 `Get-FileHash .\boox-phone.apk, .\boox-sms.apk -Algorithm SHA256`。逐项核对后再安装。以下命令适用于本机主用户 0。

```powershell
adb install --user 0 boox-phone.apk
adb install --user 0 boox-sms.apk
```

本次安装后出现过图标打不开、启动报 `Error type 3` 的情况。检查发现两个快捷方式的包状态为 `enabled=3`，即已停用。只启用这两个快捷方式后，桌面图标和跳转均恢复。

```powershell
adb shell pm enable --user 0 com.xuanzhou.booxphone
adb shell pm enable --user 0 com.xuanzhou.booxsms
```

## 四、来电没有弹窗时怎么判断

| 现象 | 本次证据 | 处理 |
| --- | --- | --- |
| 完全没有来电通知 | `addNewIncomingCall Disable` | 按第二节核对拨号器和原生接听服务 |
| 有接听按钮，没有声音 | `SKIP_RINGING`、`isVolumeOverZero=false` | 按需检查静音和铃声音量。本次保留静音 |
| 下拉有接听按钮，亮屏无弹窗 | 来电通道优先级为 5，全屏权限已授予，系统界面仍记录 `No heads up: no huns` | 使用下拉通知栏接听。锁屏表现另行验证 |

本次将 `heads_up_notifications_enabled` 从 `0` 调到 `1`，实际来电仍未弹出横幅。这个全局设置也可能影响其他应用。没有为此修改锁屏隐私，也没有更换原生电话应用。

## 五、回退与后续验证

以下为**按本次初始值推导的回退步骤，未做完整回退实测**。只恢复自己修改过的项目。系统升级后不要沿用旧接口编号。下列拨号器命令把覆盖值设回原生包名，不能证明已清除所有内部覆盖状态。

```powershell
if ((adb shell getprop ro.product.model) -ne 'P6ProC' -or
    (adb shell getprop ro.build.display.id) -ne '2026-12-08_21-40_4.3.1-rel_1208_89ae01bdd') {
    throw 'Device or build mismatch. Stop and re-check.'
}
adb shell telecom set-default-dialer org.codeaurora.dialer
adb shell service call telecom 60 i32 0
adb shell service call isms 33 i32 0
adb shell settings delete global onyx_telephony_calling_enabled
adb shell settings delete global onyx_telephony_sms_enabled
adb shell settings put global heads_up_notifications_enabled 0
```

如不再需要图标，可单独卸载 `com.xuanzhou.booxphone` 和 `com.xuanzhou.booxsms`。保留原生电话与短信应用。回退后按第一节复查。调试结束后按需关闭 USB 调试、撤销调试授权。

### 下次测试清单

- [ ] 分别在亮屏和锁屏时拨入，确认接听按钮位置、接通和双向声音。
- [ ] 在允许响铃的环境测试铃声，结束后恢复原有音量。
- [ ] 使用普通短信双向测试，再单独核对验证码送达情况。不要记录正文或验证码。
- [ ] 重启后先复查开关、默认拨号器和桌面图标，再测试通话与短信。
- [ ] 如升级固件，重新核对完整版本及接口映射，再决定是否复用。

## 参考

- [dynamicfire / boox-telecom-fix](https://github.com/dynamicfire/boox-telecom-fix) 提供了通信开关、来电拦截和服务接口的线索。上游示例使用 Root，本次在上述特定构建上用普通 ADB shell 验证。
- [dynamicfire / boox-shortcuts-fix](https://github.com/dynamicfire/boox-shortcuts-fix) 提供了原生应用的桌面快捷方式。
- [Android 电话应用与来电界面](https://developer.android.com/develop/connectivity/telecom/dialer-app) 说明了系统通知、亮屏横幅和全屏来电的关系。
