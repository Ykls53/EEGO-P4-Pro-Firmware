# EEGO P4 Pro 官方固件镜像 / Official Firmware Mirror

> **EEGO P4 Pro**（RK3326 · Android 11 · 墨水屏 552×768）
> 固件版本 **`P4HV120261111`**（Build 2026-11-11）

官方 OTA 地址一直能下，但**没有任何页面告诉你在哪**——固件 URL 藏在官方网页刷机工具
`p4flash.eegoread.cn` 的 `lib/fetchimage.js` 里。这个仓库把它和拆出来的各分区一起放到
GitHub，方便搜不到的人直接取用。

**原始官方地址**（本仓库内容即从此处下载，逐字节一致）：
```
https://ota-cdn.eegoread.cn/packages/P4/P4HV120261111.img
```

---

## ⬇️ 下载

全部文件在 **[Releases](../../releases)** 里。原包 MD5：

```
P4HV120261111.img   1,232,064,984 B   MD5 a8717efddf102617257c546ca4946482
```
（与官方服务器 `ETag` 一致，可自行 `curl -I` 校验）

> 想 **root** 这台机器？root 方法、脚本与补丁 boot 镜像已拆分到独立仓库
> **[Ykls53/EEGO-P4-Pro-Root](https://github.com/Ykls53/EEGO-P4-Pro-Root)**（MITNC-1.0 授权）。
> 本仓库只保留官方固件镜像，不声明许可。

### P4HV120261217（官方增量 OTA，非整包）

官方增量 OTA `P4-261111-261217.zip` 和用包内 `boot.img.p` 还原出的新原厂 `boot-P4HV120261217.img`
在 [Release `P4HV120261217`](../../releases/tag/P4HV120261217)。只能在原厂 `P4HV120261111` 上增量升级；
官方没有放出 `P4HV120261217` 的完整整包镜像。

---

## 📦 文件清单

### 完整固件
| 文件 | 大小 | MD5 | 用途 |
|---|---|---|---|
| `P4HV120261111.img` | 1.15 GB | `a8717efddf102617257c546ca4946482` | RKFW/RKAF 整包，全部分区都在里面 |

### 解包后的分区（省得自己拆）
| 文件 | 大小 | MD5 | 用途 |
|---|---|---|---|
| `boot.img` | 31.09 MB | `c72d3d867332e27d4aaa8a023c52ccc6` | 原厂 boot（内核 + ramdisk） |
| `super.img` | 1.05 GB | `f92b80c1b2b33c6321cf479f3d2a27da` | 动态分区容器（system/vendor/product），**Android sparse 格式** |
| `recovery.img` | 59.64 MB | `691c579d2a4d120bfe00282d32f73fed` | recovery |
| `uboot.img` | 4.00 MB | `b12fd8f2e0e8448fc940668f9b5fbf6c` | U-Boot |
| `trust.img` | 4.00 MB | `a4d3b59acf6ab91ee400e35cc604eac9` | ATF / trust |
| `baseparameter.img` | 1.00 MB | `0a3e81a88b995045029538b9441ff913` | 屏幕与硬件参数 |
| `bootloader.img` | 346 KB | `3f6179e7d9ca2f223b4f262947d5cf1d` | RKBOOT loader 包（DDR + usbplug），**救砖关键** |
| `loader_usbplug.bin` | 166 KB | `7651adcaa862678f340b7e495fda9f01` | usbplug（RKBOOT 472 条目） |
| `loader_ddr.bin` | 10 KB | `8dde6b436fda8e3b70d611ef46c6cdae` | DDR 初始化（RKBOOT 471 条目） |
| `misc.img` | 48 KB | `13d704541dbfa50ae39f44ac0f6827c0` | misc（BCB） |
| `vbmeta.img` | 4 KB | `f263d610d39e6d31c721f07f0fe1bb4f` | AVB vbmeta |
| `dtbo.img` | 623 B | `9cf196bb40f977d902ffe9b30bdb350d` | 设备树 overlay |

> `super_raw.img`（展开后 2400 MB）超过 GitHub Release 单文件 2 GB 上限，没放。
> 用下面「sparse 展开」一节自己生成，或直接用原包里的 `super.img` 让官方工具处理。

---

## ⚠️ 刷机前必读

### 1. 32 MB 读取上限（最容易误判成"设备坏了"）

RK 的 U-Boot 里写死了这段（`cmd/rockusb.c`）：

```c
if ((blkstart + blkcnt) > RKUSB_READ_LIMIT_ADDR) {
    memset(buf, 0xcc, blkcnt * SECTOR_SIZE);
    return blkcnt;              /* ← 谎报"读成功" */
}
```
`include/rockusb.h`: `#define RKUSB_READ_LIMIT_ADDR (32 * 2048)`

**含义**：从 eMMC 读 LBA ≥ `0x10000`（65536 扇区 = 32 MiB 整）的数据，**返回的全是 `0xCC`**，
既不是真实内容也不报错。

- ✅ **写入不受影响**（`rkusb_write_sector()` 没有这个判断），所以 32 MiB 以上「只写不校验」是正常的
- ❌ **别用 32 MiB 以上回读校验备份**——校验"通过"只说明两次都读到了 0xCC
- 判据：备份 MD5 若等于「同尺寸全 0xCC」的 MD5，就是根本没读到

### 2. 备份要用完整固件，别用手工 dump

手工 `rkdeveloptool rl` 备份时踩到上面那条，`boot.img` 只拿到前 7 MB、`super`/`recovery`
全是 0xCC 空壳。**拿这种备份去恢复设备 = 把 0xCC 灌进内核，直接起不来。**

本仓库的分区都是从官方整包里的 RKAF 表按 `dataOffset/size` 取出的，不是半路 dump 的。

### 3. 卡在 MaskROM 时的正确姿势

如果设备枚举成 `2207:330d` 但所有命令报超时（`Test Device Fail!` / `usb bulk send error`），
说明在 **MaskROM 阶段**：**下载 loader 走 EP0 控制传输，不是 bulk**。

用本仓库的 `bootloader.img` 里的两条目上传（`bmRequestType=0x40, bRequest=0x0C,
wIndex=0x471/0x472`，CRC16-CCITT 初值 `0xffff`，**不补零到 4096**）：

```
0x471  loader_ddr.bin        10240 B  → 发 10242 B
0x472  loader_usbplug.bin   169984 B  → 发 169986 B
```

成功后会重新枚举成 `USB-MSC` 且 SerialNo 回来。

### 4. `super.img` 是 Android sparse，不能直接写

magic `0xED26FF3A`，展开后 2400 MB。直接 `WL` 写进去 = 设备读到 sparse 头，起不来。

chunk header 的字段含义**与直觉不同**：
```
offset 0 = chunk_type  (0xCAC1 raw / 0xCAC2 fill / 0xCAC3 dont_care / 0xCAC4 crc32)
offset 4 = 块数      ← 不是字节数！
offset 8 = total_sz  ← 总字节数
outputBytes = 块数 * blk_sz
raw:       数据 = outputBytes
fill:      数据 = 4 字节模式重复 outputBytes 次
dont_care: 输出 outputBytes 个零
crc32:     数据 4 字节，不输出
```

### 5. 官方网页工具可能连不上（不是设备的问题）

`p4flash.eegoread.cn` 会对 CSW 的 `residue` 字段误判字节序，把正常的
`00 00 00 10` 读成 `0x10000000`，于是明明读到了芯片信息 `36 32 33 33`（RK3326）
仍报「连接失败：CSW residue 非 0」。

遇到这个换命令行工具（`rkdeveloptool` / `upgrade_tool` 只看 CSW status，不做这个检查）。

### 6. 别用 `adb reboot loader`

这个固件会进一个「死的」U-Boot rockusb：枚举成 `2207:330d / Mode=Loader`、SerialNo 能读出，
但 `TD`/`RCI`/`RID`/`WL` 全部超时，`clear_halt` 之后命令能写进去却收不到 CSW
（控制通道 `GET_MAX_LUN` 还正常，厂商 EP0 请求全 STALL）。**只能长按电源 10 秒物理断电**。
断电重启后 U-Boot 会自己清掉 misc 里的 `bootloader` 标记，不会循环回 loader，boot 分区也不会被动过。
刷机走 fastboot：`adb reboot fastboot`（RK 的 fastboot 没有 `boot` 命令，不能先试启再刷）。

---

## 🔧 常用操作

### 分区地址（RK3326，与 RKAF `flashOffset` 一致）

```
security      0x2000      uboot         0x4000      trust         0x6000
misc          0x8000      dtbo          0xA000      vbmeta        0xC000
boot          0xC800      recovery      0x20800     backup        0x50800
cache         0x110800    metadata      0x1D0800    baseparameter 0x1D8800
super         0x1D9000    userdata      0x689000
```

### 刷单个分区（Linux，upgrade_tool）

```bash
./upgrade_tool WL 0xC800 boot.img          # 写 boot
./upgrade_tool RL 0xC800 0x8 check.img     # 回读前 4KB 看头是不是 "ANDROID!"
./upgrade_tool RD                          # 复位进系统
```

### root

root 方法、修补脚本与补丁 boot 镜像已拆分到独立仓库
**[Ykls53/EEGO-P4-Pro-Root](https://github.com/Ykls53/EEGO-P4-Pro-Root)**（MITNC-1.0 授权）。

升级或卸载 root 时恢复原厂用本仓库 Release `P4HV120261111` 里的 `boot.img`
（MD5 `c72d3d867332e27d4aaa8a023c52ccc6`）；`P4HV120261217` 的原厂 boot 见 Release `P4HV120261217`。

---

## 📝 型号识别

| 项 | 值 |
|---|---|
| 型号 | EEGO P4 Pro（系统内 `product=P4`, `model=P4`） |
| SoC | Rockchip **RK3326**（Chip Info `36 32 33 33` = "6233"） |
| 系统 | Android 11 / SDK 30 |
| 用户空间 | 32 位 armeabi-v7a |
| 内核 | Linux 4.19.232，**ARM64**（`ARM\x64` magic） |
| 屏幕 | 552×768 墨水屏 |
| eMMC | Samsung 29820 MB / 61071360 扇区 / block 512 KB |
| Build | `P4HV120261111`（2026-11-11） |
| Bootloader | 出厂即 `verifiedbootstate=orange`、`flash.locked=0`（已解锁） |
| dm-verity | vbmeta `flags=2` → verification 已禁用，**verity 仍开启** |

官方网页刷机工具：`https://p4flash.eegoread.cn/`

---

## ⚖️ 来源与免责

- **本仓库不附 LICENSE、不声明任何许可。** 固件镜像（含解包分区）版权归 **EEGO / 相应权利人**所有，
  这里只是转存镜像，方便官方 OTA 入口难找的用户取用；原始分发地址已在顶部注明。
- 刷机有风险，变砖自负。本仓库文件均来自官方 CDN 原样下载，未做任何修改
  （`boot-P4HV120261217.img` 是用官方增量 OTA 包里的 `boot.img.p` 按原厂 `boot.img` 还原，
  SHA1 与官方 `updater-script` 里的目标值一致）。
- 若权利人认为不妥，提 issue 即删。

---

## English summary

Official firmware mirror for **EEGO P4 Pro** (Rockchip RK3326, Android 11, 552×768 e-ink).
Firmware build **`P4HV120261111`**. Files are byte-identical to the vendor OTA CDN
(`https://ota-cdn.eegoread.cn/packages/P4/P4HV120261111.img`); MD5s listed above.

Includes the full `RKFW/RKAF` package plus extracted partitions (`boot`, `super`, `recovery`,
`uboot`, `trust`, `vbmeta`, `dtbo`, `misc`, `baseparameter`, `bootloader`).

**This repo carries no LICENSE and claims no license over the images** — firmware copyright belongs to
the manufacturer; files are mirrored as-is from the official CDN.

**Three gotchas worth knowing:**
1. Rockchip U-Boot fakes reads beyond **32 MiB** with `memset(buf, 0xcc, ...)` — reads there
   are worthless, but *writes* are fine.
2. In MaskROM mode the loader download goes over **EP0 control transfers**, not bulk —
   that's why most flashing tools time out.
3. Do **not** use `adb reboot loader` on this firmware — it drops into a dead U-Boot rockusb that
   ignores every command, and only a 10-second power-button hold gets you out. Use
   `adb reboot fastboot` instead.

**Looking for root?** Root method, scripts and the Magisk-patched boot images live in a separate repo:
[Ykls53/EEGO-P4-Pro-Root](https://github.com/Ykls53/EEGO-P4-Pro-Root) (MITNC-1.0).

**`P4HV120261217`** exists only as an official incremental OTA (`P4-261111-261217.zip`) plus the stock
`boot-P4HV120261217.img` reconstructed from its `boot.img.p` — see Release `P4HV120261217`.
There is no full `P4HV120261217` image from the vendor yet.