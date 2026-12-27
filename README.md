# ZTE 远航 41S（Voyage 41）TrustOS AVB 跳过补丁

适用于中兴远航 41S（ZTE Voyage 41，UMS9620）的 `trustos_a` 分区。

文件：**`trustos_voyage41_avb_disabled.bin`**

- 大小：`0x4ee2c8`（5,169,864 字节）
- SHA-256：`97f7e461c449f549e2aa46e450d3ff3da98c5c697b077aa7aa1c3dbaff51736b`
- 适用于 a 槽（基于原机 `trustos_a.bin` + `sml_a.bin` 制作）

> 刷机有风险，请先备份原机分区。本文件只适用于以上机型、版本和槽位，不要刷入其他机型或 b 槽。仅供个人研究与维修使用。

## 相比原厂 `trustos_a.bin` 改了什么

原厂 `trustos_a.bin` 的 trustos 载荷里只有一个函数体被改了 **4 个字节**：

| 项目 | 值 |
|---|---|
| 文件偏移 | `0x77414`（trustos 虚拟地址 `0x77214`，载荷从文件 `0x200` 开始） |
| 原字节 / 指令 | `e0 03 14 2a` = `0x2a1403e0` = `mov w0, w20` |
| 修改后 | `00 00 80 52` = `0x52800000` = `mov w0, #0` |
| 作用 | `avb_slot_verify` 包装函数返回前把返回值 `w0` 清零，即恒返回 `AVB_SLOT_VERIFY_RESULT_OK` |

定位依据：

- 函数引用了日志串 `"### enter avb_slot_verify. ###"`（文件 `0xa9380` / vaddr `0xa9180`）
- xref 位于文件 `0x7733c`，所在函数文件范围 `0x772b8..0x77964`（vaddr `0x770b8..0x77764`）
- 位于函数结尾现场恢复区中的最后一条 `mov w0, ...`：`0x77418` 起是 5 条 `ldp` 恢复寄存器，随后 `ldp x29,x30` + `ret`（`0x77430`）
- 原始 trustos 载荷与打补丁后的 trustos 载荷仅 4 字节不同（`0x77414..0x77418`）

效果：启动链的 AVB 校验结果被强制视为通过，校验失败不会阻止内核加载。未修改其他 trustos 代码。

## 为什么还要把 SML 一起封装

原厂 `trustos_a.bin` 带 BSP 签名；直接改 trustos 载荷会让签名失效。

本文件使用上游 `spd_dump dis_avb_ex sml trustos`（`bsp_chsize` + `bsp_cve_2img`）的思路：用本机原厂签名 `sml_a.bin` 作签名载体，把打过补丁的 trustos 载荷放在 SML 载荷之前，重新组成：

| 偏移范围 | 大小 | 内容 |
|---|---:|---|
| `0x000000..0x000200` | `0x200` | 原厂 `sml_a` 的 DHTB 头，`mImgSize` 由 `0x20c30` 改为 `0x4edc30` |
| `0x000200..0x4cd200` | `0x4cd000` | 打过 4 字节补丁的 trustos 载荷 |
| `0x4cd200..0x4ede30` | `0x20c30` | 原厂 SML 载荷 |
| `0x4ede30..0x4ee2c8` | `0x498` | `SIMGHDR` 与原厂证书（`0x60 + 0x438`） |

外层 `SIMGHDR` 被修改的字段：`payload_offset` `0x200 → 0x4cd200`，`cert_offset` `0x20e90 → 0x4ede90`。证书字节未改。

## 校验

原厂对照：

- `trustos_a.bin`（0x600000）：`5d27e506d9339f75951f4202bbc0a6ae57d694ed15e7bbaa893fe7e1f9bbcb57`
- `sml_a.bin`（0x100000）：`e5d6b54c515d2e7d40b6bf110c5fd2bbbe8e6b6b58209a3033b20579c6f8b3c7`
- 本文件：`97f7e461c449f549e2aa46e450d3ff3da98c5c697b077aa7aa1c3dbaff51736b`

刷入后从 `trustos_a` 分区读回，前 `0x4ee2c8` 字节应与本文件一致，并且文件偏移 `0x77414` 读出 `0x52800000`（`mov w0, #0`）。

## 未做的改动

- 不修改 `nr_modem`、NV、IMEI 或 vbmeta
- 不关闭 dm-verity
- 不保证改变 `ro.boot.verifiedbootstate` 的显示

本包只在已解锁 bootloader 的 a 槽设备上做过刷入后的读回校验；其它固件版本、锁定状态或 b 槽未验证。请自行备份原机 `trustos_a.bin`，刷回原厂文件即可回滚。
