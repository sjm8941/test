# forlinx-cmd

Forlinx OK 板级命令行工具源码（OK8275 / OK9075）。

## 内容

| 目录 | 产物 | 说明 |
|---|---|---|
| `quectelCM/` | `quectelCM` | Quectel 蜂窝模块连接管理工具（QMI/MBIM） |
| `uarttest/` | `fltest_uarttest` | 串口测试工具 |
| `watchdog/` | `fltest_watchdog` | 看门狗测试工具 |

顶层 `Makefile` 遍历三个子目录。

## 来源

取自 OK QLI 2.1.1 SDK 的 `apps/forlinx-cmd/`（源码，非预编译二进制）。

## 版权

- `quectelCM/`：Copyright (c) 2016-2020 Quectel Wireless Solution, Co., Ltd.
  Quectel Wireless Solution Proprietary and Confidential.
  见 `quectelCM/NOTICE`（明确允许 Quectel 客户修改与再分发）。
- `uarttest/`、`watchdog/`：Forlinx 自研，无第三方版权声明。

## 构建

各子目录独立 Makefile：

```sh
make -C uarttest
make -C watchdog
make -C quectelCM release
```

注意 `quectelCM` 只有 `release` / `debug` 目标，没有 `all`。

## 在 Yocto 中的使用

`meta-forlinx` 的 `recipes-apps/forlinx-cmd/forlinx-cmd_1.0.bb`
通过 `SRC_URI = "git://..."` 拉取本仓库。
