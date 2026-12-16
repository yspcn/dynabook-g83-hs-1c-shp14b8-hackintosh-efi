# dynabook G83/HS（单 C 口 / 板载 4G 内存板 / SHP14B8 屏幕）黑苹果 EFI

本仓库提供适用于 **Toshiba / dynabook G83/HS（11 代 Tiger Lake、单 Type-C 口、板载 4GB 内存主板、Sharp SHP14B8 / LQ133M1JW41 内屏）** 的 OpenCore 黑苹果 EFI，已在 **macOS Sequoia 15.8.3** 上实测完整驱动核显加速、Wi-Fi、蓝牙、AirDrop、声卡、内置数字麦克风、I2C 触控板、亮度快捷键与 Windows 双系统引导。

> [!IMPORTANT]
> 本仓库 `EFI/OC/config.plist` 中的 **SMBIOS 三码（`SystemSerialNumber`、`MLB`、`SystemUUID`、`ROM`）已清空**，使用前请务必用 [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) 选择 `MacBookPro16,2` 生成你自己的三码填入。

---

## 硬件配置（实机验机报告）

| 硬件项 | 型号 / 规格 | 驱动状态 |
|---|---|---|
| **机型 / 主板** | dynabook G83/HS（单 C 口、板载 4GB + 可扩展内存槽，Tiger Lake-LP，BIOS 5.40） | ✅ |
| **处理器** | Intel Core i5-1135G7（4C8T，Tiger Lake-UP3） | ✅（仿冒 Ice Lake `5QYH` + XCPM） |
| **核显** | Intel Iris Xe Graphics 80EU（`8086:9A49`） | ✅（Dynabook WhateverXe 0.9.0 + Graphics 0.4.6 + 2-lane 补丁） |
| **内屏面板** | **Sharp SHP14B8（LQ133M1JW41，13.3" 1920×1080 eDP）** | ✅（需配合 `scripts/repatch.sh` 一字节补丁） |
| **无线网卡** | Intel Wi-Fi 6 AX201 160MHz（`8086:A0F0`） | ✅（ForbiddenItlwm 0.7.0-beta.4，支持 AirDrop） |
| **蓝牙** | Intel Wireless Bluetooth（`8087:0026`） | ✅（IntelBluetoothFirmware 2.5.4 + BlueToolFixup + BTLEAdvFixup 0.9.13） |
| **有线网卡** | Intel Ethernet Connection (13) I219-V（`8086:15FC`） | ✅（IntelMausiEthernet） |
| **声卡** | Realtek ALC257（`10EC:0257`，`alcid=11`） | ✅（AppleALC / SimpleHDA 1.0.3） |
| **内置麦克风** | Intel Smart Sound DMIC（`8086:AE20`） | ✅（TGLDmic 0.5.0 + TGLDmic-HAL-startup-fix） |
| **触控板 / 键盘** | I2C-HID `TOSB1001` / PS/2 `MSFT0001` | ✅（VoodooI2C + VoodooI2CHID + SSDT-TPAD + 亮度快捷键补丁） |
| **固态硬盘** | NVMe SSD（SM2263EN/SM2263XT 等，已禁用 NVMeFix 避免冷启竞态） | ✅ |
| **读卡器** | Realtek PCIe CardReader（`10EC:522A`） | ✅（BIOS / 系统支持） |
| **睡眠与唤醒** | S0ix Modern Standby（同步上游 1.5.4） | ✅（已实测接电合盖整夜正常唤醒、电池合盖整夜正常唤醒；S0ixStandby 0.9.2 + DeepIdleInputWake 1.1.1 + GPE `_L6F` 修复） |
| **双系统** | macOS + Windows UEFI 双引导 | ✅（OpenCanopy + `CustomSMBIOSGuid = true`） |

---

## 目录结构

```text
.
├── EFI/
│   ├── BOOT/BOOTx64.efi
│   └── OC/
│       ├── ACPI/          # 含 SSDT-RTCAWAC、SSDT-PNLF-XSPNLF、SSDT-TPAD、SSDT-G83-Brightness 及 S0ix 睡眠表
│       ├── Drivers/       # OpenRuntime、OpenCanopy、HfsPlus、ResetNvramEntry
│       ├── Kexts/         # Dynabook WhateverXe 0.9.0、ForbiddenItlwm、BTLEAdvFixup、S0ixStandby 0.9.2、DeepIdleInputWake 等
│       ├── Resources/     # OpenCanopy 图形引导主题
│       └── config.plist   # 已清空三码，默认关闭 -v 跑码，csr-active-config = 0x803
├── scripts/
│   └── repatch.sh         # SHP14B8 / LQ133M1JW41 eDP 2-lane 一字节补丁脚本（LF 无 BOM）
└── README.md
```

---

## 安装与配置步骤

### 1. BIOS 设置
- 关闭 **Secure Boot**（其他保持默认；如存在 Intel VMD 选项请设为关闭/AHCI）。

### 2. 填写三码（必做）
使用 [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) 选择 `MacBookPro16,2` 生成三码，填入 `EFI/OC/config.plist` 的 `PlatformInfo -> Generic`：
- `SystemSerialNumber`
- `MLB`
- `SystemUUID`
- `ROM`（12 位随机 MAC 地址，转 Base64 或用 OCAuxiliaryTools 填写）

### 3. 安装 macOS 并开启核显加速（SHP14B8 面板关键步骤）
> [!WARNING]
> **SHP14B8（Sharp LQ133M1JW41）面板必须打 `repatch.sh` 补丁！**
> 苹果原厂 `AppleIntelTGLGraphicsFramebuffer` 会把固件建立好的 2-lane eDP 链路降级为 1-lane，导致 `Phase 1 of link training failed` 黑屏。

1. 用本 EFI 引导完成 macOS 安装并进入桌面（此时尚未安装图形组件，为 7MB VESA 亮屏状态）。
2. 下载并双击安装 [WhateverXe Graphics v0.4.6](https://github.com/b00t0x/WhateverXe-Graphics/releases/tag/v0.4.6)（若系统设置弹窗提示允许系统扩展，点允许）。
3. **安装完成提示“重新启动”时，先不要点重启！**
4. 打开「终端」，执行本仓库自带的补丁脚本：
   ```bash
   sudo bash /路径/scripts/repatch.sh --reboot
   ```
   待输出 `PATCHED ... 回读 OK` 并自动重启后，即可点亮 1080p 内屏并开启完整 Iris Xe 硬件加速。

### 4. 开启内置数字麦克风（可选）
进入桌面后下载并安装 [TGLDmic-HAL-startup-fix.pkg](https://github.com/xiananliu/TGLDmic-HAL-Fix/releases/download/hal-startup-fix-1/TGLDmic-HAL-startup-fix.pkg)，重启后在 **系统设置 → 声音 → 输入** 中选择 `Internal Microphone (TGLDmic)`。

### 5. 双系统部署提示
将 `EFI/BOOT` 和 `EFI/OC` 复制到硬盘 EFI 分区的 `EFI\` 目录下，**务必保留原有的 `EFI\Microsoft` 文件夹**。本配置已开启 `CustomSMBIOSGuid = true` 与 `UpdateSMBIOSMode = Custom`，通过 OpenCore 引导 Windows 不会污染 Windows 硬件 SMBIOS 信息。

---

## 常见问题

- **系统小版本更新后再次黑屏？**
  系统更新会覆盖 `/Library/KernelCollections/AuxiliaryKernelExtensions.kc`，需重新执行一次 `sudo bash scripts/repatch.sh --reboot` 即可恢复。
- **为什么不能开启完整 SIP（`csr-active-config = 00000000`）？**
  核显驱动加载与 `repatch.sh` 补丁依赖 `CSR_ALLOW_UNTRUSTED_KEXTS`，本配置已收紧至最小必要值 `AwgAAA==`（`0x00000803`），保留系统密封卷只读保护。

---

## 致谢与上游参考

- [xiananliu/g83-11gen-hackintosh-tahoe-efi](https://github.com/xiananliu/g83-11gen-hackintosh-tahoe-efi)（同步至 EFI 1.5.4：Dynabook WhateverXe 0.9.0、S0ixStandby 0.9.2、DeepIdleInputWake、GPE `_L6F` 中断风暴修复、亮度快捷键、TGLDmic）
- [Yuanwenfei/dynabook-G83-EFI-LQ133M1JW41](https://github.com/Yuanwenfei/dynabook-G83-EFI-LQ133M1JW41)（Sharp LQ133M1JW41 / SHP14B8 eDP 链路训练取证与 `repatch.sh` 一字节补丁）
- [b00t0x/WhateverXe](https://github.com/b00t0x/WhateverXe) & [WhateverXe-Graphics](https://github.com/b00t0x/WhateverXe-Graphics)
- [Acidanthera](https://github.com/acidanthera)（OpenCore、Lilu、VirtualSMC、AppleALC 等）
