# RISC-V 软件生态进展 · 第 88 期·2026 年 11 月汇总

## 本期亮点

## RuyiSDK IDE / Eclipse Plugin

## RuyiSDK IDE / VSCode Plugin

## RuyiSDK 包管理器

## RuyiSDK 网站更新

## V8 / Chromium

## Spidermonkey / Firefox

## OpenJDK

## Go

## GNU Toolchain

## LLVM Team

## MLIR / Buddy Compiler

## opensbi

## 罗云翔测试团队
（包含 SAIL 和 ACT 测试部分）

2026年11月，RuyiSDK测试团队围绕 Ruyi 包管理器、RuyiSDK Imager 与 RuyiCode/RuyiVSCode 插件开展测试，完成 RuyiSDK 0.54.0-beta.20261102 与 0.55.0-beta.20261120 两个测试版本的系列测试与测试报告，每版覆盖 33 个平台测试结果，均符合出口标准准予发版；持续反馈 ruyi-imager 与 ruyisdk-vscode-extension 新增缺陷并完成回归验证。RuyiSDK 网站完成全站暗色主题与设计系统翻新、多语言检测记忆及 tryruyi/device 页面的 WebUSB fastboot 与 dd 刷写能力，当月提交 31 个 PR。RuyiSDK 示例库和课程方面，board-docs 新增 SpacemiT V100-C2201 程序编译、Milk-V Jupiter2 ONNX Runtime 与 YOLOv8、K3 Pico-ITX ResNet50 等四项实例；ROS2 RISC-V 课程完成 CoM260 Kit 第 16—23 章移植与验证，覆盖 Nav2 导航、路径规划、行为树、视觉与多传感器融合 SLAM。RISC-V 操作系统支持矩阵持续更新 LicheePi 4A、CanMV K230、BPI-F3 下新版本操作系统的中英文测试报告并修复表格生成构建。RuyiAI 方面，buddy-mlir 推进 torch 2.15 测试矩阵与 LLVM 发布流程修复（NVPTX/AMDGPU 与 lld、dump() 符号、zstd 打包），triton-riscv 完成升级 Triton 3.9.0 并移除全部补丁、nightly/release CI、Python stable ABI 单 wheel、AMD 后端编译支持及与 buddy 的 LLVM 解耦和包体积优化（约 970 MB → 576 MB）。SAIL/ACT 合并 Smcsrind/Sscsrind 扩展、Zca 编码处理与 V 扩展合法性修复，提交非对齐 LR/SC 页错误修复，跟进 Zl 长指令扩展对齐并在 spike 实现比对一致，调研 IME 扩展更新；Ztt 分支完成手写源码化与 manual 同步校验。团队还参加 11 月 1 日中国科学院科学节 RISC-V 展位演示与互动，与进迭时空开展 RuyiSDK ROS2 课程建设交流，与达摩院开会交流 RVI CSC RISC-V 中国区认证事宜，团队成员在 11 月桂林评价大会参与了 RuyiAI 的系列报告，团队成员11月通过国标、军标内审员取证合格。

### 1. RuyiSDK

#### 1.1 RuyiSDK测试

- [RuyiSDK 0.54.0-beta.20261102 版本系列测试](https://gitee.com/yunxiangluo/ruyisdk-test/blob/master/20261103/README.md)
本版本测试覆盖 33 个平台与架构；本版本开始 GitHub 上游使用 macOS 26 镜像，测试环境同步更新；新增 ruyi 二进制兼容性检查功能的测试。系列测试结果如下：

1. [Debian13 x86_64 测试结果](https://gitee.com/yunxiangluo/ruyisdk-test/blob/master/20261103/RUYI_包管理_Debian13_x86_64_测试结果.md)
2. [Debian13 riscv64 测试结果](https://gitee.com/yunxiangluo/ruyisdk-test/blob/master/20261103/RUYI_包管理_Debian13_riscv64_测试结果.md)
3. [Debian13 aarch64 测试结果](https://gitee.com/yunxiangluo/ruyisdk-test/blob/master/20261103/RUYI_包管理_Debian13_aarch64_测试结果.md)
4. [Debian sid x86_64 测试结果](https://gitee.com/yunxiangluo/ruyisdk-test/blob/master/20261103/RUYI_包管理_Debiansid_x86_64_测试结果.md)
5. [Debian sid aarch64 测试结果](https://gitee.com/yunxiangluo/ruyisdk-test/blob/master/20261103/RUYI_包管理_Debiansid_aarch64_测试结果.md)
6. [Ubuntu24.04 x86_64 测试报告](https://gitee.com/yunxiangluo/ruyisdk-test/blob/master/20261103/RUYI_包管理_Ubuntu24.04_x86_64_测试结果.md)
7. [Ubuntu24.04 riscv64 测试结果](https://gitee.com/yunxiangluo/ruyisdk-test/blob/master/20261103/RUYI_包管理_Ubuntu24.04_riscv64_测试结果.md)
8. [Ubuntu24.04 aarch64 测试结果](https://gitee.com/yunxiangluo/ruyisdk-test/blob/master/20261103/RUYI_包管理_Ubuntu24.04_aarch64_测试结果.md)
9. [Ubuntu26.04 x86_64 测试结果](https://gitee.com/yunxiangluo/ruyisdk-test/blob/master/20261103/RUYI_包管理_Ubuntu26.04_x86_64_测试结果.md)
10. [Ubuntu26.04 riscv64 测试结果](https://gitee.com/yunxiangluo/ruyisdk-test/blob/master/20261103/RUYI_包管理_Ubuntu26.04_riscv64_测试结果.md)
11. [Ubuntu26.04 aarch64 测试结果](https://gitee.com/yunxiangluo/ruyisdk-test/blob/master/20261103/RUYI_包管理_Ubuntu26.04_aarch64_测试结果.md)
12. [openEuler24.03 sp1 x86_64 测试结果](https://gitee.com/yunxiangluo/ruyisdk-test/blob/master/20261103/RUYI_包管理_openEuler24.03sp1_x86_64_测试结果.md)
13. [openEuler24.03 sp1 aarch64 测试结果](https://gitee.com/yunxiangluo/ruyisdk-test/blob/master/20261103/RUYI_包管理_openEuler24.03sp1_aarch64_测试结果.md)
14. [openEuler24.03 sp2 x86_64 测试结果](https://gitee.com/yunxiangluo/ruyisdk-test/blob/master/20261103/RUYI_包管理_openEuler24.03sp2_x86_64_测试结果.md)
15. [openEuler24.03 sp2 aarch64 测试结果](https://gitee.com/yunxiangluo/ruyisdk-test/blob/master/20261103/RUYI_包管理_openEuler24.03sp2_aarch64_测试结果.md)
16. [openEuler25.03 x86_64 测试结果](https://gitee.com/yunxiangluo/ruyisdk-test/blob/master/20261103/RUYI_包管理_openEuler25.03_x86_64_测试结果.md)
17. [openEuler25.03 aarch64 测试结果](https://gitee.com/yunxiangluo/ruyisdk-test/blob/master/20261103/RUYI_包管理_openEuler25.03_aarch64_测试结果.md)
18. [openKylin x86_64 测试结果](https://gitee.com/yunxiangluo/ruyisdk-test/blob/master/20261103/RUYI_包管理_openKylin_x86_64_测试结果.md)
19. [openKylin riscv64 测试结果](https://gitee.com/yunxiangluo/ruyisdk-test/blob/master/20261103/RUYI_包管理_openKylin_riscv64_测试结果.md)
20. [openKylin aarch64 测试结果](https://gitee.com/yunxiangluo/ruyisdk-test/blob/master/20261103/RUYI_包管理_openKylin_aarch64_测试结果.md)
21. [Fedora42 x86_64 测试结果](https://gitee.com/yunxiangluo/ruyisdk-test/blob/master/20261103/RUYI_包管理_Fedora42_x86_64_测试结果.md)
22. [Fedora42 aarch64 测试结果](https://gitee.com/yunxiangluo/ruyisdk-test/blob/master/20261103/RUYI_包管理_Fedora42_aarch64_测试结果.md)
23. [Fedora43 x86_64 测试结果](https://gitee.com/yunxiangluo/ruyisdk-test/blob/master/20261103/RUYI_包管理_Fedora43_x86_64_测试结果.md)
24. [Fedora43 aarch64 测试结果](https://gitee.com/yunxiangluo/ruyisdk-test/blob/master/20261103/RUYI_包管理_Fedora43_aarch64_测试结果.md)
25. [Deepin23 x86_64 测试报告](https://gitee.com/yunxiangluo/ruyisdk-test/blob/master/20261103/RUYI_包管理_Deepin23_x86_64_测试结果.md)
26. [Deepin23 riscv64 测试报告](https://gitee.com/yunxiangluo/ruyisdk-test/blob/master/20261103/RUYI_包管理_Deepin23_riscv64_测试结果.md)
27. [Deepin25 x86_64 测试报告](https://gitee.com/yunxiangluo/ruyisdk-test/blob/master/20261103/RUYI_包管理_Deepin25_x86_64_测试结果.md)
28. [Deepin25 riscv64 测试报告](https://gitee.com/yunxiangluo/ruyisdk-test/blob/master/20261103/RUYI_包管理_Deepin25_riscv64_测试结果.md)
29. [Deepin25 aarch64 测试报告](https://gitee.com/yunxiangluo/ruyisdk-test/blob/master/20261103/RUYI_包管理_Deepin25_aarch64_测试结果.md)
30. [OpenCloudOS 9.4 x86_64 测试结果](https://gitee.com/yunxiangluo/ruyisdk-test/blob/master/20261103/RUYI_包管理_OpenCloudOS_x86_64_测试结果.md)
31. [OpenCloudOS 9.4 aarch64 测试结果](https://gitee.com/yunxiangluo/ruyisdk-test/blob/master/20261103/RUYI_包管理_OpenCloudOS_aarch64_测试结果.md)
32. [Archlinux x86_64 测试结果](https://gitee.com/yunxiangluo/ruyisdk-test/blob/master/20261103/RUYI_包管理_Archlinux_x86_64_测试结果.md)
33. [macOS aarch64 测试结果](https://gitee.com/yunxiangluo/ruyisdk-test/blob/master/20261103/RUYI_包管理_macOS_arm64_测试结果.md)

- RuyiSDK 0.54.0 版本文档测试遗留缺陷（上一版本遗留 2 个缺陷）：

  | 缺陷      | 问题等级 | 备注 |
  | ----------- | ----------- | --- |
  | [关于 fastboot 的文档提示 #95](https://github.com/ruyisdk/docs/issues/95) | 严重 | 建立新的 [issue](https://github.com/ruyisdk/ruyisdk/issues/52) 进行更新，正在修复中 |

- RuyiSDK 0.54.0 版本 packages-index 测试：无新增缺陷。

- RuyiSDK 0.54.0 版本 Ruyi 包管理器 pytest 系统测试遗留缺陷：

  | 缺陷      | 问题等级 | 备注 |
  | ----------- | ----------- | --- |
  | [Occasional pygit2 failures during testing #415](https://github.com/ruyisdk/ruyi/issues/415) | 一般 | 已有 issue 回复 |

- RuyiSDK 0.54.0 版本 Eclipse IDE 发版测试：本版本没有同步发版的版本，已停止功能更新。遗留缺陷：

  | 缺陷      | 问题等级 | 备注 |
  | ----------- | ----------- | --- |
  | [命令执行提示框可以任意关闭且无法重新打开 #82](https://github.com/ruyisdk/ruyisdk-eclipse-plugins/issues/82) | 建议 |  |
  | [虚拟环境建立的项目绑定问题 #84](https://github.com/ruyisdk/ruyisdk-eclipse-plugins/issues/84) | 建议 |  |
  | [安装插件时 Eclipse 提示未签名 #85](https://github.com/ruyisdk/ruyisdk-eclipse-plugins/issues/85) | 建议 |  |
  | [New Virtual environment添加虚拟环境时响应时间过长 #177](https://github.com/ruyisdk/ruyisdk-eclipse-plugins/issues/177) | 建议 |  |
  | [用户无法直观获知项目当前启用的虚拟环境 #191](https://github.com/ruyisdk/ruyisdk-eclipse-plugins/issues/191) | 建议 |  |
  | [select package 不可用 #196](https://github.com/ruyisdk/ruyisdk-eclipse-plugins/issues/196) | 建议 |  |

- RuyiSDK 0.54.0 版本 VSCode IDE 发版测试：本版本 VSCode 插件同步发版，插件测试报告见 [ruyisdk-vscode-extension-test v0.1.8](https://github.com/ruyisdk-test/ruyisdk-vscode-extension-test/tree/v0.1.8)，缺陷修复与新增情况见下文「RuyiVSCode 插件缺陷」。

- RuyiSDK 0.54.0 版本测试结论：本版本包含遗留的严重缺陷，均按照修复时间表修复中；本版本测试新增一般缺陷，修复代码进入下一版本；本版本 VSCode 插件同步发版。RuyiSDK 0.54.0-beta.20261102 版本 Ruyi 包管理器和 v0.1.7 版本 VSCode IDE 插件符合出口标准，准予发版。

- [RuyiSDK 0.55.0-beta.20261120 版本系列测试](https://gitee.com/yunxiangluo/ruyisdk-test/blob/master/20261123/README.md)

本版本 macOS 测试继续使用 GitHub 上游 macOS 26 镜像，测试环境保持同步；新增 `ruyi config` 命令（含相对 XDG 路径和布尔类型键，issue [#510](https://github.com/ruyisdk/ruyi/issues/510)、[#514](https://github.com/ruyisdk/ruyi/issues/514)）、manifest 文件名 SemVer 健壮性（[#520](https://github.com/ruyisdk/ruyi/pull/520)）、porcelain 模式下载进度（[#521](https://github.com/ruyisdk/ruyi/pull/521)）等功能的测试，pytest 用例数由 53 增至 59。系列测试结果如下：

1. [Debian13 x86_64 测试结果](https://gitee.com/yunxiangluo/ruyisdk-test/blob/master/20261123/RUYI_包管理_Debian13_x86_64_测试结果.md)
2. [Debian13 riscv64 测试结果](https://gitee.com/yunxiangluo/ruyisdk-test/blob/master/20261123/RUYI_包管理_Debian13_riscv64_测试结果.md)
3. [Debian13 aarch64 测试结果](https://gitee.com/yunxiangluo/ruyisdk-test/blob/master/20261123/RUYI_包管理_Debian13_aarch64_测试结果.md)
4. [Debian sid x86_64 测试结果](https://gitee.com/yunxiangluo/ruyisdk-test/blob/master/20261123/RUYI_包管理_Debiansid_x86_64_测试结果.md)
5. [Debian sid aarch64 测试结果](https://gitee.com/yunxiangluo/ruyisdk-test/blob/master/20261123/RUYI_包管理_Debiansid_aarch64_测试结果.md)
6. [Ubuntu24.04 x86_64 测试报告](https://gitee.com/yunxiangluo/ruyisdk-test/blob/master/20261123/RUYI_包管理_Ubuntu24.04_x86_64_测试结果.md)
7. [Ubuntu24.04 riscv64 测试结果](https://gitee.com/yunxiangluo/ruyisdk-test/blob/master/20261123/RUYI_包管理_Ubuntu24.04_riscv64_测试结果.md)
8. [Ubuntu24.04 aarch64 测试结果](https://gitee.com/yunxiangluo/ruyisdk-test/blob/master/20261123/RUYI_包管理_Ubuntu24.04_aarch64_测试结果.md)
9. [Ubuntu26.04 x86_64 测试结果](https://gitee.com/yunxiangluo/ruyisdk-test/blob/master/20261123/RUYI_包管理_Ubuntu26.04_x86_64_测试结果.md)
10. [Ubuntu26.04 riscv64 测试结果](https://gitee.com/yunxiangluo/ruyisdk-test/blob/master/20261123/RUYI_包管理_Ubuntu26.04_riscv64_测试结果.md)
11. [Ubuntu26.04 aarch64 测试结果](https://gitee.com/yunxiangluo/ruyisdk-test/blob/master/20261123/RUYI_包管理_Ubuntu26.04_aarch64_测试结果.md)
12. [openEuler24.03 sp1 x86_64 测试结果](https://gitee.com/yunxiangluo/ruyisdk-test/blob/master/20261123/RUYI_包管理_openEuler24.03sp1_x86_64_测试结果.md)
13. [openEuler24.03 sp1 aarch64 测试结果](https://gitee.com/yunxiangluo/ruyisdk-test/blob/master/20261123/RUYI_包管理_openEuler24.03sp1_aarch64_测试结果.md)
14. [openEuler24.03 sp2 x86_64 测试结果](https://gitee.com/yunxiangluo/ruyisdk-test/blob/master/20261123/RUYI_包管理_openEuler24.03sp2_x86_64_测试结果.md)
15. [openEuler24.03 sp2 aarch64 测试结果](https://gitee.com/yunxiangluo/ruyisdk-test/blob/master/20261123/RUYI_包管理_openEuler24.03sp2_aarch64_测试结果.md)
16. [openEuler25.03 x86_64 测试结果](https://gitee.com/yunxiangluo/ruyisdk-test/blob/master/20261123/RUYI_包管理_openEuler25.03_x86_64_测试结果.md)
17. [openEuler25.03 aarch64 测试结果](https://gitee.com/yunxiangluo/ruyisdk-test/blob/master/20261123/RUYI_包管理_openEuler25.03_aarch64_测试结果.md)
18. [openKylin x86_64 测试结果](https://gitee.com/yunxiangluo/ruyisdk-test/blob/master/20261123/RUYI_包管理_openKylin_x86_64_测试结果.md)
19. [openKylin riscv64 测试结果](https://gitee.com/yunxiangluo/ruyisdk-test/blob/master/20261123/RUYI_包管理_openKylin_riscv64_测试结果.md)
20. [openKylin aarch64 测试结果](https://gitee.com/yunxiangluo/ruyisdk-test/blob/master/20261123/RUYI_包管理_openKylin_aarch64_测试结果.md)
21. [Fedora42 x86_64 测试结果](https://gitee.com/yunxiangluo/ruyisdk-test/blob/master/20261123/RUYI_包管理_Fedora42_x86_64_测试结果.md)
22. [Fedora42 aarch64 测试结果](https://gitee.com/yunxiangluo/ruyisdk-test/blob/master/20261123/RUYI_包管理_Fedora42_aarch64_测试结果.md)
23. [Fedora43 x86_64 测试结果](https://gitee.com/yunxiangluo/ruyisdk-test/blob/master/20261123/RUYI_包管理_Fedora43_x86_64_测试结果.md)
24. [Fedora43 aarch64 测试结果](https://gitee.com/yunxiangluo/ruyisdk-test/blob/master/20261123/RUYI_包管理_Fedora43_aarch64_测试结果.md)
25. [Deepin23 x86_64 测试报告](https://gitee.com/yunxiangluo/ruyisdk-test/blob/master/20261123/RUYI_包管理_Deepin23_x86_64_测试结果.md)
26. [Deepin23 riscv64 测试报告](https://gitee.com/yunxiangluo/ruyisdk-test/blob/master/20261123/RUYI_包管理_Deepin23_riscv64_测试结果.md)
27. [Deepin25 x86_64 测试报告](https://gitee.com/yunxiangluo/ruyisdk-test/blob/master/20261123/RUYI_包管理_Deepin25_x86_64_测试结果.md)
28. [Deepin25 riscv64 测试报告](https://gitee.com/yunxiangluo/ruyisdk-test/blob/master/20261123/RUYI_包管理_Deepin25_riscv64_测试结果.md)
29. [Deepin25 aarch64 测试报告](https://gitee.com/yunxiangluo/ruyisdk-test/blob/master/20261123/RUYI_包管理_Deepin25_aarch64_测试结果.md)
30. [OpenCloudOS 9.4 x86_64 测试结果](https://gitee.com/yunxiangluo/ruyisdk-test/blob/master/20261123/RUYI_包管理_OpenCloudOS_x86_64_测试结果.md)
31. [OpenCloudOS 9.4 aarch64 测试结果](https://gitee.com/yunxiangluo/ruyisdk-test/blob/master/20261123/RUYI_包管理_OpenCloudOS_aarch64_测试结果.md)
32. [Archlinux x86_64 测试结果](https://gitee.com/yunxiangluo/ruyisdk-test/blob/master/20261123/RUYI_包管理_Archlinux_x86_64_测试结果.md)
33. [macOS aarch64 测试结果](https://gitee.com/yunxiangluo/ruyisdk-test/blob/master/20261123/RUYI_包管理_macOS_arm64_测试结果.md)

- RuyiSDK 0.55.0 版本缺陷情况：文档测试遗留缺陷（fastboot 文档提示 #95，严重，正在修复中）与 Ruyi 包管理器 pytest 遗留缺陷（pygit2 偶发失败 #415，一般）同 0.54.0 版本（见上文）；packages-index 测试无新增缺陷。

- RuyiSDK 0.55.0 版本测试结论：本版本包含遗留的严重缺陷，均按照修复时间表修复中；本版本没有同步发版的 VSCode 插件。RuyiSDK 0.55.0-beta.20261120 版本 Ruyi 包管理器符合出口标准，准予发版。

- RuyiSDK Imager 测试：针对下载、刷写与界面交互开展功能测试、问题排查与回归验证，并开展 Ruyi Imager website 测试，整理反馈问题、提交 PR 并跟进修复
  - [ruyisdk/ruyi-imager#25](https://github.com/ruyisdk/ruyi-imager/pull/25)（已合并）
  - [ruyisdk/ruyi-imager#26](https://github.com/ruyisdk/ruyi-imager/pull/26)（已提交）
  - [ruyisdk-test/test-working#28](https://github.com/ruyisdk-test/test-working/pull/28)

- RuyiSDK Imager 新增缺陷：

  | 缺陷      | 问题等级 | 备注 |
  | ----------- | ----------- | --- |
  | [下载镜像无法暂停，关窗无确认 #23](https://github.com/ruyisdk/ruyi-imager/issues/23) | 一般 |  |
  | [刷写过程中关闭窗口没有确认，设备可能只写入一部分 #24](https://github.com/ruyisdk/ruyi-imager/issues/24) | 严重 |  |
  | [界面上看不到占用、没有清理入口 #27](https://github.com/ruyisdk/ruyi-imager/issues/27) | 建议 |  |

- RuyiSDK Imager 回归测试缺陷：

  | 缺陷      | 问题等级 | 备注 |
  | ----------- | ----------- | --- |
  | [中文 Windows 下 CLI 的帮助信息显示乱码 #6](https://github.com/ruyisdk/ruyi-imager/issues/6) | 一般 |  |
  | [子命令不支持 -h/--help，且只打印帮助时退出码为 0 #7](https://github.com/ruyisdk/ruyi-imager/issues/7) | 一般 |  |
  | [镜像同时支持多块板卡时，只在第一块板下显示（MusePi Pro 少了 6 个 Bianbu 镜像）#8](https://github.com/ruyisdk/ruyi-imager/issues/8) | 一般 |  |
  | [Lichee RV（sipeed-licheerv）在界面中完全不可见，镜像只归到 related 的第一块板 #9](https://github.com/ruyisdk/ruyi-imager/issues/9) | 一般 |  |
  | [支持 spacemit-k3-v1 刷写策略 #10](https://github.com/ruyisdk/ruyi-imager/issues/10) | 严重 |  |
  | [GUI 没有“仅下载”入口，慢速网络下必须全程连接设备 #11](https://github.com/ruyisdk/ruyi-imager/issues/11) | 一般 |  |
  | [搜索无匹配时列表空白，但选择按钮仍可点击，点击后落到默认第一项 #20](https://github.com/ruyisdk/ruyi-imager/issues/20) | 建议 |  |

- RuyiCode / RuyiVSCode 插件测试：针对安装、搜索、包展示与版本状态开展测试与回归验证，测试报告 PR 已合并
  - [ruyisdk-test/ruyisdk-vscode-extension-test#15](https://github.com/ruyisdk-test/ruyisdk-vscode-extension-test/pull/15)
  - [ruyisdk-test/ruyisdk-codeai-extension-test#3](https://github.com/ruyisdk-test/ruyisdk-codeai-extension-test/pull/3)

- RuyiVSCode 插件新增缺陷与修复情况：

  | 缺陷      | 问题等级 | 备注 |
  | ----------- | ----------- | --- |
  | [安装进度总大小取自 curl 截断值，与悬浮提示的索引精确值不一致 #270](https://github.com/ruyisdk/ruyisdk-vscode-extension/issues/270) | 建议 | 0.54.0 版本测试报告新增缺陷 |
  | [搜索有结果时仍提示“未找到结果” #271](https://github.com/ruyisdk/ruyisdk-vscode-extension/issues/271) | 一般 | 0.54.0 版本已修复 |
  | [ruyi 里的包 board-util/wlink，侧边栏完全看不到 #272](https://github.com/ruyisdk/ruyisdk-vscode-extension/issues/272) | 一般 | 0.54.0 版本已修复 |
  | [ruyi 低版本提示重复 ruyi 前缀 #273](https://github.com/ruyisdk/ruyisdk-vscode-extension/issues/273) | 建议 | 0.54.0 版本测试报告新增缺陷 |

- RuyiVSCode 插件回归测试缺陷：

  | 缺陷      | 问题等级 | 备注 |
  | ----------- | ----------- | --- |
  | [包树搜索会将输入强制转为小写 #252](https://github.com/ruyisdk/ruyisdk-vscode-extension/issues/252) | 一般 |  |
  | [新闻搜索会将输入强制转为小写 #253](https://github.com/ruyisdk/ruyisdk-vscode-extension/issues/253) | 一般 |  |
  | [下载进度显示的软件包大小偏小（单位进制不一致）#254](https://github.com/ruyisdk/ruyisdk-vscode-extension/issues/254) | 一般 |  |
  | [版本状态显示错误：正式版被标为预览版，最新预览版被标为旧版 #255](https://github.com/ruyisdk/ruyisdk-vscode-extension/issues/255) | 一般 |  |

#### 1.2 RuyiSDK开发和测试开发

- [ruyisdk/packages-index](https://github.com/ruyisdk/packages-index)
packages-index 是 RuyiSDK 的包元数据仓库，为 ruyi 客户端提供包索引和同步数据源。本月提交 7 个 PR，主要为板卡镜像版本更新与下载链接修复。
	- [board-image/openbsd-riscv64-live: remove version 7.6.0 #232](https://github.com/ruyisdk/packages-index/pull/232)
	- [board-image/canmv-*-k230: fix broken download links #234](https://github.com/ruyisdk/packages-index/pull/234)
	- [board-image/openbsd-riscv64-live: bump to version 8.0 #237](https://github.com/ruyisdk/packages-index/pull/237)
	- [board-image/freebsd-riscv64-mini-live: bump to version 14.5 #238](https://github.com/ruyisdk/packages-index/pull/238)
	- [board-image/buildroot-sdk-sipeed-licheervnano: bump to version 0.20261109.0 #239](https://github.com/ruyisdk/packages-index/pull/239)
	- [board-image/armbian-orangepi-rv2-minimal: bump to version 26.11.0-trunk.120 #241](https://github.com/ruyisdk/packages-index/pull/241)
	- [board-image/armbian-starfive-visionfive2-minimal: bump to version 26.11.0-trunk.120 #242](https://github.com/ruyisdk/packages-index/pull/242)

- [ruyisdk-test/ruyi-pytest](https://github.com/ruyisdk-test/ruyi-pytest)
Ruyi 包管理器 pytest 自动化测试仓库，本月提交 2 个 commit。
	- tests: add bin compat test for 0.54.0 [660b968](https://github.com/ruyisdk-test/ruyi-pytest/commit/660b968b6a8e5bbbb99196f8b9bbfda836ebbaff)
	- tests: cover 0.55 config, XDG, SemVer and porcelain download changes [44bfb37](https://github.com/ruyisdk-test/ruyi-pytest/commit/44bfb3797ddb0121ae4978a7380b2e2414a412f0)

- [ruyisdk-test/ruyi-image-mirror](https://github.com/ruyisdk-test/ruyi-image-mirror)
RuyiSDK 镜像源仓库，本月提交 1 个 commit。
	- ci: allow forced dated releases and bundle provisioning plugins [704874b](https://github.com/ruyisdk-test/ruyi-image-mirror/commit/704874bcf6ff633d419a55bd661a91cd56c33292)

- [ruyisdk-test/ruyi-imager-webview](https://github.com/ruyisdk-test/ruyi-imager-webview)
RuyiSDK Imager WebView 前端仓库，本月提交 2 个 commit。
	- [a91c84a...e1224ef](https://github.com/ruyisdk-test/ruyi-imager-webview/compare/a91c84a4f84841de67aa7e62d925f020bbe146ff...e1224efecf2fce04f0411b0b7d3d09ca67100e11) 1,896 additions and 0 deletions

- [ruyisdk-test/ruyi-imager-electron](https://github.com/ruyisdk-test/ruyi-imager-electron)
RuyiSDK Imager Electron 前端仓库，本月提交 15 个 commit。
	- [b738b96...3385058](https://github.com/ruyisdk-test/ruyi-imager-electron/compare/b738b966840bf9a84017fda14c57fecfd03176f6...3385058d9d420b0d27fc9caa3032e56a34ca370f) 6,347 additions and 0 deletions

#### 1.3 RuyiSDK开发示例库和示例库网站开发

- Ruyi 示例文档库：
	- 仓库：[ruyisdk/board-docs](https://github.com/ruyisdk/board-docs)
	- 开发板示例文档扩充：
		- SpacemiT V100-C2201：新增中英文板卡概述、HelloWorld 与 CoreMark 示例，覆盖 Ubuntu 26.04 下 Ruyi GCC、LLVM 的环境准备、编译和运行；两套工具链均完成板端 HelloWorld 输出及 CoreMark CRC 校验，并补齐中英文开发板矩阵入口，见 [PR #58](https://github.com/ruyisdk/board-docs/pull/58)。
		- Milk-V Jupiter2：新增 ONNX Runtime 中文示例，整理模型获取、Python 与 C-- 推理、SpaceMIT Execution Provider 与 CPU 的结果对照及性能测试步骤，见 [PR #57](https://github.com/ruyisdk/board-docs/pull/57)。
		- Milk-V Jupiter2：新增 YOLOv8 中文示例，覆盖模型与测试图片准备、RuyiSDK 编译环境、推理引擎链接、图片目标检测和性能测试，见 [PR #59](https://github.com/ruyisdk/board-docs/pull/59)。
		- SpaceMIT K3 Pico-ITX：新增四份中文示例，整理 Bianbu 4.0.7 下的依赖安装、Ruyi GCC 编译、运行命令与结果，本月已合并，见 [PR #61](https://github.com/ruyisdk/board-docs/pull/61)。
			- ResNet50 图片分类：编译 Vision 组件与 C-- 示例，使用 SpaceMIT Execution Provider 输出图片前五个类别及置信度。
			- Silero VAD 语音活动检测：编译并运行 CPU 推理示例，补充模型准备、依赖链接及运行结果。
			- OpenBLAS SGEMM：编译测试程序并链接厂商数学库，校验矩阵乘法结果，记录单线程耗时与吞吐率。
			- SpineRuntime 多核任务执行：显式选择 K3 后端，完成八个任务的执行、同步与平方结果校验。
		- HiFive Premier P550：完成 ResNet50 CPU 推理示例验证及文档整理，PR 于 12 月 1 日补交，见 [PR #62](https://github.com/ruyisdk/board-docs/pull/62)。
	- 文档维护：将 85 份教程中的 Ruyi 安装命令统一为 `stable/latest` 固定下载链接，同步调整文件名、中英文贡献指南与文档模板，见 [PR #60](https://github.com/ruyisdk/board-docs/pull/60)。

- board-docs-frontend：
	- 项目仓库：[DuoQilai/board-docs-frontend](https://github.com/DuoQilai/board-docs-frontend)
	- 在线站点：[中文入口](https://boards.ruyisdk.org/)；[英文入口](https://boards.ruyisdk.org/en/)
	- 接入 CoM260 Kit 第 16—17 章 Nav2 架构与全局代价地图的教案、实验及章节导航，见 [PR #17](https://github.com/DuoQilai/board-docs-frontend/pull/17)。
	- 接入第 18—19 章全局与局部路径规划课程，改为按课程清单确定展示范围，见 [PR #19](https://github.com/DuoQilai/board-docs-frontend/pull/19)。
	- 接入第 20—21 章行为树、恢复行为与视觉 SLAM 课程，支持无独立实验的章节、共用实验链接定位及 Markdown 标题锚点，见 [PR #20](https://github.com/DuoQilai/board-docs-frontend/pull/20)。
	- 同步第 22—23 章多传感器融合 SLAM 与导航综合实训，补齐课程页面和实验入口，见 [Commit 66b7900](https://github.com/DuoQilai/board-docs-frontend/commit/66b7900128889d1acb63e923222709cf42efba6d)。
	- 校正课程子模块记录的提交，恢复课程内容同步，见 [PR #18](https://github.com/DuoQilai/board-docs-frontend/pull/18)。
	- 为示例页面增加右键事件上报，向父 WebView 传递指针位置与选中文本，供 VS Code 插件接入右键菜单，见 [PR #21](https://github.com/DuoQilai/board-docs-frontend/pull/21)。

- RISC-V ROS 2 机器人操作系统编程课程
	- 项目仓库：[ROS2_RISCV](https://gitee.com/yunxiangluo/ROS2_RISCV)；[GitHub 镜像](https://github.com/DuoQilai/ROS2_RISCV)
	- CoM260 Kit 课程移植与验证：完成第 16—23 章 C--17 教学示例、教案、实验手册及配套素材，采用 CoM260 板端运行与 x86 Gazebo／RViz 仿真联动验证。
		- 第 16—17 章：完成 Nav2 架构、导航客户端、行为树及全局代价地图示例；验证多目标导航、取消停车、障碍标记与清除、膨胀层参数调整，补充双端构建、终端记录和连续录像，见 [PR !9](https://gitee.com/yunxiangluo/ROS2_RISCV/pulls/9)。
		- 第 18—19 章：完成 Dijkstra、A* 等全局规划及 DWB、RPP、MPPI 局部控制示例，验证规划器对照、箱体避让、走廊通行及异常停止；补齐共用 Nav2 实验的六个练习，并修复 RViz 关闭时的异常退出，见 [PR !10](https://gitee.com/yunxiangluo/ROS2_RISCV/pulls/10)。
		- 第 20—21 章：完成行为树、恢复动作、三车调度与视觉 SLAM 教案及 C-- 示例；验证旋转、后退、取消停车、RGB-D 仿真建图，以及 ORB-SLAM3、DSO、VINS-Mono、LVI-SAM 的板端运行，整理公开录包回放、轨迹评估与配套视频；相机输入采用仿真或数据集，见 [PR !11](https://gitee.com/yunxiangluo/ROS2_RISCV/pulls/11)。
		- 第 22—23 章：完成多传感器时间同步、IMU 预积分、EKF 融合、Cartographer 建图与导航综合实训；验证地图保存和处理、四目标导航、两轮巡逻、三车调度及自动探索，补充 RGB-D 仿真、录包回放、截图和连续录像，并完善 Nav2 操作说明，见 [PR !12](https://gitee.com/yunxiangluo/ROS2_RISCV/pulls/12)。
	- 课程清单维护：补齐第 16—17 章 RISC-V 与 x86 版本的教案、实验映射，见 [PR #5](https://github.com/DuoQilai/ROS2_RISCV/pull/5)。

#### 1.4 RuyiSDK网站

- 主题、布局与设计系统：
	- [feat(theme): add dark mode and refresh the light design system site-wide #615](https://github.com/ruyisdk/ruyisdk-website/pull/615)
	- [components(home): unify partner logo responsive sizing #616](https://github.com/ruyisdk/ruyisdk-website/pull/616)
	- [layout: unify page spacing and back-to-top positioning #617](https://github.com/ruyisdk/ruyisdk-website/pull/617)
	- [theme: place the color mode switch below back to top #620](https://github.com/ruyisdk/ruyisdk-website/pull/620)
	- [icons: use lucide glyphs in download cards #621](https://github.com/ruyisdk/ruyisdk-website/pull/621)
	- [Little fox for #620 #621 #622](https://github.com/ruyisdk/ruyisdk-website/pull/622)
	- [pages(riscv-specs): align the layout with the shared page design #624](https://github.com/ruyisdk/ruyisdk-website/pull/624)
- 国际化：
	- [Update English and German translations #619](https://github.com/ruyisdk/ruyisdk-website/pull/619)
	- [i18n: detect and remember the preferred language #625](https://github.com/ruyisdk/ruyisdk-website/pull/625)
- 浏览器端板卡刷写（tryruyi／device 页面，WebUSB fastboot 与 dd 刷写策略）：
	- [ci(packages-api): export provisioning plugins during index generation #626](https://github.com/ruyisdk/ruyisdk-website/pull/626)
	- [feat(tryruyi): provision board images over WebUSB fastboot #629](https://github.com/ruyisdk/ruyisdk-website/pull/629)
	- [fix(tryruyi): extract local images in place and stabilize the flashing sidebar #630](https://github.com/ruyisdk/ruyisdk-website/pull/630)
	- [feat(tryruyi): add a localized device flashing guide #631](https://github.com/ruyisdk/ruyisdk-website/pull/631)
	- [feat(tryruyi): add a graphical WebUSB image provisioner #632](https://github.com/ruyisdk/ruyisdk-website/pull/632)
	- [Fix #576 #633](https://github.com/ruyisdk/ruyisdk-website/pull/633)
	- [feat(device): support dd-v1 provisioning #634](https://github.com/ruyisdk/ruyisdk-website/pull/634)
	- [pages(downloads): preserve filenames when decoding fails #635](https://github.com/ruyisdk/ruyisdk-website/pull/635)
	- [fix(device): keep flashing locked until disk write and verification finish #636](https://github.com/ruyisdk/ruyisdk-website/pull/636)
	- [fix(device): prevent reopening an active image directory picker #637](https://github.com/ruyisdk/ruyisdk-website/pull/637)
	- [fix(device): prepare all images before selecting target disks #638](https://github.com/ruyisdk/ruyisdk-website/pull/638)
	- [feat(device): use desktop mirror downloads when available #639](https://github.com/ruyisdk/ruyisdk-website/pull/639)
	- [fix(device): distinguish image download failures from local errors #640](https://github.com/ruyisdk/ruyisdk-website/pull/640)
	- [feat(device): select dd target disks in the sidebar #641](https://github.com/ruyisdk/ruyisdk-website/pull/641)
	- [fix(device): require in-page disk selection for dd provisioning #642](https://github.com/ruyisdk/ruyisdk-website/pull/642)
	- [fix(device): remove the redundant disk selection cancel action #643](https://github.com/ruyisdk/ruyisdk-website/pull/643)
	- [fix(device): preload the provisioning runtime #644](https://github.com/ruyisdk/ruyisdk-website/pull/644)
	- [feat(device): show image extraction progress #645](https://github.com/ruyisdk/ruyisdk-website/pull/645)
	- [Fix #532 #646](https://github.com/ruyisdk/ruyisdk-website/pull/646)
	- [build(device): use ruyi-imager-core submodule #647](https://github.com/ruyisdk/ruyisdk-website/pull/647)
	- [fix(ci): check out the head commit of automated update PRs #648](https://github.com/ruyisdk/ruyisdk-website/pull/648)
	- [pages(device): document browser flashing limits and image updates #649](https://github.com/ruyisdk/ruyisdk-website/pull/649)
	- [update contact email #650](https://github.com/ruyisdk/ruyisdk-website/pull/650)
	- [pages(flasher): add WebUSB fastboot flashing with board profiles #596(关闭)](https://github.com/ruyisdk/ruyisdk-website/pull/596)

#### 1.5 RuyiSDK双周报

- 补充第 80 期支持矩阵、P550 与 Jupiter2 示例，以及 CoM260 Kit、K3 Pico-ITX 课程入口进展，见 [PR #398](https://github.com/ruyisdk/wechat-articles/pull/398)。
- 补充第 81 期 LicheePi 4A 测试报告、Jupiter2 ONNX Runtime、V100-C2201 示例及 CoM260 Kit 第 16—19 章课程进展，见 [PR #408](https://github.com/ruyisdk/wechat-articles/pull/408)。

### 2. RuyiAI

- buddy-compiler/buddy-mlir
	- `[ci] Add pytorch 2.15 to the test matrix` 合并  https://github.com/buddy-compiler/buddy-mlir/pull/1026
		- x64／arm64／riscv64 测试矩阵加入 torch 2.15（Ruyi 索引 riscv64 已有 2.15.0），矩阵覆盖 2.15…2.11
		- `test_resize_enlarge.py` 由 `aten.resize_` 改为 `aten.resize`：2.15 的 AOT autograd functionalization 拒绝 enlarging view 的 resize_，torch.compile 同样失败，graph 到不了 ResizeOp

	- `[CI] Release LLVM with the NVPTX/AMDGPU targets and lld enabled` 合并  https://github.com/buddy-compiler/buddy-mlir/pull/1027
		- release 的 LLVM 打开 NVPTX／AMDGPU target 并启用 lld，为 Triton 3.9 上游的链接需求铺路
		- LLVM cache key 纳入 projects／runtimes／targets 配置哈希，配置变化不会再命中旧缓存

	- `[CI] Build LLVM as a shared library by default` 关闭  https://github.com/buddy-compiler/buddy-mlir/pull/1060
		- 试验 `LLVM_BUILD_DYLIB=ON`：opt/llc 92/92 MB → 269 KB/177 KB、libLLVM.so 126 MB；triton 侧 triton-shared-opt／libtriton.so 118/455 MB → 68/396 MB
		- 但 Triton 与 libtriton_amd_codegen 都默认静态链接，切动态会冲突，dylib 还会导出 test target 导致下游构建 gtest；结论是成本高于收益，改走 strip debug（#116），开关仍保留并纳入 LLVM_CONFIG_HASH

	- `Build LLVM with dump() support`  合并  https://github.com/buddy-compiler/buddy-mlir/pull/1062
		- tarball 用 `-DLLVM_ENABLE_ASSERTIONS=OFF` 构建，连带关掉了只在该开关或 `LLVM_ENABLE_DUMP` 下才定义的 `dump()` 辅助函数；nightly 1113 起 `libMLIRIR.a` 里 `mlir::Operation::dump()` 等符号消失，Triton 的 debug helper 直接链接失败
		- 在 `scripts/release.sh` 补上 `-DLLVM_ENABLE_DUMP=ON`

	- `[ci] Release LLVM with dump() support`  合并  https://github.com/buddy-compiler/buddy-mlir/pull/1074
		- #1062 只覆盖 `llvm-multitarget`，而 nightly 从 `main` 构建，已发布的 tarball 仍缺 `dump()`（`release/v0.1.5` 里只有 `dumpPretty()`）
		- 把开关补进发布流程，保证正式 release 与 nightly 行为一致

	- `Pack the LLVM and buddy tarballs with zstd`  合并  https://github.com/buddy-compiler/buddy-mlir/pull/1077
		- riscv64 的 LLVM 安装包 gzip 后 2047 MB，超过 GitHub 单文件 2 GiB 上限，`nightly/v0.1.5.dev20261120` 发布时报 422
		- 不改安装内容，只改打包：strip 二进制与共享库、去掉 MLIR Python bindings（wheel 里已有）、LLVM 与 buddy 都改用 `zstd -19 --long=27`；LLVM 1965/2047 MB → 795/840 MB，buddy 257/264 MB → 约 180 MB
		- 产物改为 `*.tar.zst`，triton-riscv 的 `setup.sh` 同步支持，落地后需跑一次 `llvm_cache_mode=clean`

- RuyiAI-Stack/triton-riscv
	- `Bump Triton to main (3.9.0)`  合并  https://github.com/RuyiAI-Stack/triton-riscv/pull/98
		- 升到 Triton 3.9.0，删掉全部 6 个补丁（`patches/` 与 `apply_patches.sh`），改用未打补丁的上游 Triton；插件改走 Triton plugin（`backend/__init__.py`）
		- 适配 typed MLIR builders；scripts 重构为 `env.sh`／`setup.sh`／`build.sh`；单份 Triton 安装产出单 wheel

	- `[ci] Publish a nightly every day and a release at the weekend`  合并  https://github.com/RuyiAI-Stack/triton-riscv/pull/99
		- 每天出 nightly、周末出正式 release
		- 测试并行开到 16 进程；V100 上继续加无收益，反而因编译缓存争用变慢

	- `[build] Build against the Python stable ABI`  合并  https://github.com/RuyiAI-Stack/triton-riscv/pull/100
		- `TRITON_STABLE_ABI=ON` → cp312-abi3 单 wheel 覆盖 3.12-，发布矩阵从 3 个 Python 版本收成 1 个
		- 修 `release.sh` 硬编码 gcc-toolset-14（manylinux 已滚到 15，导致 clang 找不到 crtbeginS.o／-lstdc--），改为先装 clang 再启用所有 toolset

	- `[build] Fix the release wheel and the failing checkout cleanup`  合并  https://github.com/RuyiAI-Stack/triton-riscv/pull/101
		- 发布的 wheel 缺 entry_points，运行时报 `0 active drivers ([])`：containers 未设 `TRITON_PLUGIN_DIRS`，copy_externals 为空；release.sh 导出变量并断言 wheel 已注册 triton_shared
		- riscv64 上 `actions/checkout@v6` 的 Post Checkout 静默失败，回退到 v4

	- `[build] Add AMD support`  合并  https://github.com/RuyiAI-Stack/triton-riscv/pull/102
		- riscv64 上让 AMD 后端可编译：setup.sh 用 `LLVM_SYSPATH` 编 `libtriton_amd_codegen.so`（88 MB），`TRITON_AMD_CODEGEN_PATH` 指向该文件
		- 目前只能编译 gfx942，执行仍需 ROCm

	- `[docs] Add Tutorials`  草稿  https://github.com/RuyiAI-Stack/triton-riscv/pull/103
		- 新增两个 notebook（RVV 向量化、SpacemiT IME matmul）与跑 tutorials 的 CI

	- `[docs] Update the README`  合并  https://github.com/RuyiAI-Stack/triton-riscv/pull/105
		- README 改为以 wheel 安装开头（包索引、LLVM 压缩包、单个 `LLVM_SYSPATH` 变量），源码路径收敛到 `make setup`
		- quick start 改为展示实际 RVV 反汇编（vsetivli／vle32.v／vfadd.vv／vse32.v）；release wheel 顺带发到包索引，nightly 版本加 `.dev<date>` 后缀

	- `[examples] Fix the flaggems suite for the newest torch`  合并  https://github.com/RuyiAI-Stack/triton-riscv/pull/106
		- torch 2.15 下 7 个 flaggems 失败：5 个 test_median 因 build 无 `Tensor.names`，`_has_names` 抛 AttributeError，改为防御式读取；2 个 test_sinh 的 fp16 用 1e-4 容差不可能过（实测 6.6e-4）
		- riscv 测试矩阵去掉 torch 2.10

	- `[ci] Fix lit test on python3.14`  合并  https://github.com/RuyiAI-Stack/triton-riscv/pull/107
		- README 的二进制安装指向 GitHub releases（包索引还没有 triton／buddy）
		- py3.14 下 lit 崩溃：`shutil.which('lit')` 选到 LLVM 树里 module 级调 `main()` 的 lit，Linux 3.14 默认 forkserver 会重新 import 而炸；把构建解释器的 bin 放到 PATH 最前

	- `[backend] Activate GPU backend by default`  关闭  https://github.com/RuyiAI-Stack/triton-riscv/pull/108
		- 原方案让 riscv64 上 GPU 驱动优先于 CPU 驱动，但 `is_active()` 恒 True，导致同时出现 2 个 active drivers
		- 由 Sakura286 的 #110 接管并修正（GPU 驱动优先、AMD codegen 库改由 build.sh 增量构建、`TRITON_AMD_CODEGEN_PATH` 仅在库存在时导出），本 PR 关闭

	- `[backend] Rename the plugin to riscv`  草稿  https://github.com/RuyiAI-Stack/triton-riscv/pull/109
		- `name.conf` 决定安装包名与 entry point，插件原名 `triton.backends.triton_shared`，但 target 报的是 `cpu`、选项已叫 `triton_riscv`；改为 `riscv`，与上游按 target family 命名（nvidia／amd）的做法对齐
		- `TRITON_DEFAULT_BACKEND=triton_shared` → `riscv`；工具名仍是 triton-shared-opt，C-- 侧不动；顺带修 60 个文件里的 19 处 ruff 违规

	- `[ci] Fix release script`  合并  https://github.com/RuyiAI-Stack/triton-riscv/pull/111
		- `release.sh` 删 riscv64 AMD 段时按首个 `scripts/build.sh` 切，把引号切坏，报 `unexpected EOF`
		- `checkout@v4`／`setup-python@v5` 被 GitHub 强制 Node24 后 post step 静默失败（3833 个测试全过仍判红），升到 v7

	- `[docs] The AMD GPU backend needs a torch with ROCm`  合并  https://github.com/RuyiAI-Stack/triton-riscv/pull/112
		- AMD 后端靠 `torch.version.hip` 激活；riscv64 包索引目前只有 CPU-only torch，所以 RX 7900 XTX 上也只能回落到 CPU

	- `[ci] Set GITHUB_TOKEN before build triton`  合并  https://github.com/RuyiAI-Stack/triton-riscv/pull/113
		- 自建 riscv64 runner 匿名 git 401，FetchContent 拉 googletest 失败；抽出 `scripts/_git-auth.sh`，CI 与 release.sh 共用，无 token 时 no-op

	- `[build] Strip the bundled tools completely`  合并  https://github.com/RuyiAI-Stack/triton-riscv/pull/116
		- `--strip-unneeded` 仍保留 debug 段，triton-shared-opt 有 407 MB；改 `--strip-all` 后 118 MB，整包约 970 MB → 576 MB（-40%）
		- 否决了用 buddy-llc 替代 llc 的方案（不退出进程）

	- `[deps] Bump triton buddy and llvm`  合并  https://github.com/RuyiAI-Stack/triton-riscv/pull/123
		- 后端与 buddy 的 LLVM 彻底解耦：CPU 后端不再把 MLIR 及其 LLVM 链进 `libtriton.so`（`-DTRITON_SHARED_BUILD_CPU_BACKEND=OFF`），新增 `llvm-hash.txt` 单独 pin Triton 所需的 LLVM，`buddy-opt`／`buddy-llc` 等只以独立进程、文本 IR 的方式参与
		- RISC-V 补丁不再需要进 Triton 的 LLVM；收尾阶段接入 zstd 工具链包、manylinux 镜像按 digest pin、AMD codegen 并行编译、lowering 时丢弃 `tt.annotate`、deallocation 前先提升 buffer

	- `[test] buddy nightly 1113 on top of the decoupling`  关闭  https://github.com/RuyiAI-Stack/triton-riscv/pull/124
		- 验证 #123 的解耦结论：`buddy-hash.txt` 切到 nightly 1113、`llvm-hash.txt` 留在 1103，确认 buddy 升级不再牵动 Triton 构建
		- 跑通后关闭，结论并入 #123，不留重复分支

	- `[build] Strip the copies the wheel actually packages`  合并  https://github.com/RuyiAI-Stack/triton-riscv/pull/125
		- wheel 仍有约 500 MB，因为 `release.sh` 的 strip 打在 wheel 不打包的路径上：triton-shared-opt 在 `backend/bin`（打包的是 cmake POST_BUILD 复制到 `build/wheel-staging` 的那份，398 MB）、libtriton.so 在 `python/triton/_C`（`bdist_wheel` 复制 `build/lib` 那份，442 MB）、libtriton_amd_codegen.so 在 `amd/lib` 与 `amd/codegen/build` 各一份（84 MB×2）
		- 改为对每份实际打包的副本都 strip、删掉重复的 cmake build 树、strip 不生效时直接报错，并在发布前校验体积防止回归

- triton-lang/triton
	- `[Frontend] Add tl.asin, tl.acos, tl.atan and tl.atan2`  关闭  https://github.com/triton-lang/triton/pull/12599
		- 为 Triton 前端补反三角函数；maintainer 表示 libdevice 已覆盖，暂不做一等公民，关闭

- 其他：
	- ruyisdk/sail-riscv [`ztt` 分支](https://github.com/ruyisdk/sail-riscv/tree/ztt) 11/12 重推：Ztt 模型改为手写源码，去掉 configure 时从 manual-main/instructions.json 生成编码的 Ruby 生成器，改为提交产物并加 `check_manual_sync.py --strict` 校验；分支领先 master 61、落后 21，共涉及 300 文件，仍未开 PR；isa-sim 侧无新提交
	- 评审并合并社区提交的 [triton-riscv #110](https://github.com/RuyiAI-Stack/triton-riscv/pull/110)：riscv64 上 GPU 驱动优先于 CPU 驱动，修正 2 个 active drivers 的问题

### 3. RISC-V 操作系统支持矩阵

- 仓库：[ruyisdk/support-matrix](https://github.com/ruyisdk/support-matrix)
- LicheePi 4A：将 RevyOS 中英文报告更新至 20260504，在 8 GB 内存／32 GB eMMC 板卡完成刷写、串口登录、有线 SSH 与 Xfce 桌面验证，更新系统信息、录屏及桌面截图，见 [PR #413](https://github.com/ruyisdk/support-matrix/pull/413)。
- CanMV K230：更新 Linux - RT-Smart SDK v2.0 中英文报告，补充当前镜像、硬件信息、解压刷写步骤、串口运行记录及录屏；新增 RT-Smart Only 中英文报告，记录 2026-11-25 每日构建的启动、shell 交互、SmartIPC 启动及首次 Wi-Fi 探测现象，见 [PR #415](https://github.com/ruyisdk/support-matrix/pull/415)。
- BPI-F3：将 Armbian Noble 中英文报告更新至 26.11.3，补充 Ubuntu 24.04 Minimal 镜像、6.18.65 内核、SD 卡刷写、串口登录、系统运行状态及录屏，见 [PR #416](https://github.com/ruyisdk/support-matrix/pull/416)。
- BPI-F3：更新 openKylin 2.0-SP2 与 openEuler 25.09 中英文报告，补充串口登录、HDMI 桌面、系统信息、录屏和截图；整理 openEuler Xfce 安装步骤，并记录软件重启进入下载模式、断电重新上电恢复启动的现象，见 [PR #417](https://github.com/ruyisdk/support-matrix/pull/417)。
- 构建维护：修复系统依赖下载失败后 Cairo 缺失的问题，改为直接安装依赖并提前检查 Cairo，完成中英文支持矩阵表格生成验证，见 [PR #414](https://github.com/ruyisdk/support-matrix/pull/414)。

### 4. RISC-V 开发板编译工具链测试

- 开发板测试素材：新增 V100-C2201 的 GCC、LLVM 编译器测试条目，整理 HelloWorld、CoreMark 测试脚本、终端录制、视频与结果截图，更新测试总表，见 [PR #9](https://github.com/DuoQilai/asciinema/pull/9)。

### 5. SAIL和ACT

#### 5.1 SAIL和ACT开发

- [sail-riscv#956](https://github.com/riscv/sail-riscv/pull/956)：推进合并，为 sail-riscv 添加 Smcsrind/Sscsrind 扩展支持。
- [sail-riscv#2123](https://github.com/riscv/sail-riscv/pull/2123)：提交并合并，修复 sail-riscv 在 Zca 被配置禁用下对非特殊的编码仍会以 16 位指令方式处理的问题，并添加 first-party-test。
- [sail-riscv#1924](https://github.com/riscv/sail-riscv/pull/1924)：推进合并，修复 Sail 在 V 扩展单点存储／加载时只计算当前块合法性而忽略整体合法性的问题。
- [sail-riscv#2164](https://github.com/riscv/sail-riscv/pull/2164)：提交，修复在非对齐 LR/SC 下 Sail 报访问错误的 bug（按道理是该报页错误）。
- Zl 长指令扩展：跟进扩展最新更新，将 Sail 中的实现与最新扩展对齐，见 [`longinst` 分支](https://github.com/KotorinMinami/sail-riscv/tree/longinst)；并在 spike 上实现最新 Zl 扩展，与 Sail 版本比对，行为一致，见 [riscv-isa-sim `longinst` 分支](https://github.com/KotorinMinami/riscv-isa-sim/tree/longinst)。
- IME 扩展：调研扩展更新，在 Sail 上同步更新实现，见 [`ime-p8` 分支](https://github.com/KotorinMinami/sail-riscv/tree/ime-p8)。

其他重要产出（厂商合作要求无公开链接）：

- Ztt 相关模型工作在 ruyisdk fork 上推进。
- 厂商合作开发工作，产出不公开。

### 6. 活动

- 11 月 1 日参加中国科学院科学节，开展创工坊 B 区 RISC-V 展位（小架构、大神通）科普演示活动，相关报道见 [央视新闻视频](https://content-static.cctvnews.cctv.com/snow-book/video.html?item_id=5982553481273996242&t=1793486314849&toc_style_id=video_default&track_id=A6FEAC69-1757-488E-96BD-EDAB5C814222_815186749994&share_to=wechat)。
- 团队成员参加桂林评价大会，参与 RuyiAI 系列报告。
- 与进迭时空开展 RuyiSDK ROS2 课程建设交流。
- 与达摩院开会交流 RISC-V 中国区认证事宜，围绕 RISC-V 国际基金会（RVI）CSC 认证体系在国内落地的方式进行交流。
- 参加内审员取证培训，考试合格获得国标和军标内审员资格证书。

### 7. 职工

#### 7.1 蔡玮霖

- 测试 Ruyi 0.54.0 和 0.55.0 测试版本提交测试报告
    - [!104 Add 0.54.0 test report](https://gitee.com/yunxiangluo/ruyisdk-test/pulls/104)
    - [!105 Add 0.55.0 test report](https://gitee.com/yunxiangluo/ruyisdk-test/pulls/105)
- ruyisdk-website 仓库关闭 1 个 pr
    - [pages(flasher): add WebUSB fastboot flashing with board profiles #596](https://github.com/ruyisdk/ruyisdk-website/pull/596)
- ruyisdk-website 仓库审核 1 个 pr
    - [update contact email #650](https://github.com/ruyisdk/ruyisdk-website/pull/650)
- ruyisdk-website 仓库提交 31 个 pr
    - [feat(theme): add dark mode and refresh the light design system site-wide #615](https://github.com/ruyisdk/ruyisdk-website/pull/615)
    - [components(home): unify partner logo responsive sizing #616](https://github.com/ruyisdk/ruyisdk-website/pull/616)
    - [layout: unify page spacing and back-to-top positioning #617](https://github.com/ruyisdk/ruyisdk-website/pull/617)
    - [Update English and German translations #619](https://github.com/ruyisdk/ruyisdk-website/pull/619)
    - [theme: place the color mode switch below back to top #620](https://github.com/ruyisdk/ruyisdk-website/pull/620)
    - [icons: use lucide glyphs in download cards #621](https://github.com/ruyisdk/ruyisdk-website/pull/621)
    - [Little fox for #620 #621 #622](https://github.com/ruyisdk/ruyisdk-website/pull/622)
    - [pages(riscv-specs): align the layout with the shared page design #624](https://github.com/ruyisdk/ruyisdk-website/pull/624)
    - [i18n: detect and remember the preferred language #625](https://github.com/ruyisdk/ruyisdk-website/pull/625)
    - [ci(packages-api): export provisioning plugins during index generation #626](https://github.com/ruyisdk/ruyisdk-website/pull/626)
    - [feat(tryruyi): provision board images over WebUSB fastboot #629](https://github.com/ruyisdk/ruyisdk-website/pull/629)
    - [fix(tryruyi): extract local images in place and stabilize the flashing sidebar #630](https://github.com/ruyisdk/ruyisdk-website/pull/630)
    - [feat(tryruyi): add a localized device flashing guide #631](https://github.com/ruyisdk/ruyisdk-website/pull/631)
    - [feat(tryruyi): add a graphical WebUSB image provisioner #632](https://github.com/ruyisdk/ruyisdk-website/pull/632)
    - [Fix #576 #633](https://github.com/ruyisdk/ruyisdk-website/pull/633)
    - [feat(device): support dd-v1 provisioning #634](https://github.com/ruyisdk/ruyisdk-website/pull/634)
    - [pages(downloads): preserve filenames when decoding fails #635](https://github.com/ruyisdk/ruyisdk-website/pull/635)
    - [fix(device): keep flashing locked until disk write and verification finish #636](https://github.com/ruyisdk/ruyisdk-website/pull/636)
    - [fix(device): prevent reopening an active image directory picker #637](https://github.com/ruyisdk/ruyisdk-website/pull/637)
    - [fix(device): prepare all images before selecting target disks #638](https://github.com/ruyisdk/ruyisdk-website/pull/638)
    - [feat(device): use desktop mirror downloads when available #639](https://github.com/ruyisdk/ruyisdk-website/pull/639)
    - [fix(device): distinguish image download failures from local errors #640](https://github.com/ruyisdk/ruyisdk-website/pull/640)
    - [feat(device): select dd target disks in the sidebar #641](https://github.com/ruyisdk/ruyisdk-website/pull/641)
    - [fix(device): require in-page disk selection for dd provisioning #642](https://github.com/ruyisdk/ruyisdk-website/pull/642)
    - [fix(device): remove the redundant disk selection cancel action #643](https://github.com/ruyisdk/ruyisdk-website/pull/643)
    - [fix(device): preload the provisioning runtime #644](https://github.com/ruyisdk/ruyisdk-website/pull/644)
    - [feat(device): show image extraction progress #645](https://github.com/ruyisdk/ruyisdk-website/pull/645)
    - [Fix #532 #646](https://github.com/ruyisdk/ruyisdk-website/pull/646)
    - [build(device): use ruyi-imager-core submodule #647](https://github.com/ruyisdk/ruyisdk-website/pull/647)
    - [fix(ci): check out the head commit of automated update PRs #648](https://github.com/ruyisdk/ruyisdk-website/pull/648)
    - [pages(device): document browser flashing limits and image updates #649](https://github.com/ruyisdk/ruyisdk-website/pull/649)
- packages-index 仓库提交 7 个 pr
    - [board-image/openbsd-riscv64-live: remove version 7.6.0 #232](https://github.com/ruyisdk/packages-index/pull/232)
    - [board-image/canmv-\*-k230: fix broken download links #234](https://github.com/ruyisdk/packages-index/pull/234)
    - [board-image/openbsd-riscv64-live: bump to version 8.0 #237](https://github.com/ruyisdk/packages-index/pull/237)
    - [board-image/freebsd-riscv64-mini-live: bump to version 14.5 #238](https://github.com/ruyisdk/packages-index/pull/238)
    - [board-image/buildroot-sdk-sipeed-licheervnano: bump to version 0.20261109.0 #239](https://github.com/ruyisdk/packages-index/pull/239)
    - [board-image/armbian-orangepi-rv2-minimal: bump to version 26.11.0-trunk.120 #241](https://github.com/ruyisdk/packages-index/pull/241)
    - [board-image/armbian-starfive-visionfive2-minimal: bump to version 26.11.0-trunk.120 #242](https://github.com/ruyisdk/packages-index/pull/242)
- ruyisdk-test/ruyi-pytest 仓库提交 2 个 commit
    - tests: add bin compat test for 0.54.0 [660b968](https://github.com/ruyisdk-test/ruyi-pytest/commit/660b968b6a8e5bbbb99196f8b9bbfda836ebbaff)
    - tests: cover 0.55 config, XDG, SemVer and porcelain download changes [44bfb37](https://github.com/ruyisdk-test/ruyi-pytest/commit/44bfb3797ddb0121ae4978a7380b2e2414a412f0)
- ruyisdk-test/ruyi-image-mirror 仓库提交 1 个 commit
    - ci: allow forced dated releases and bundle provisioning plugins [704874b](https://github.com/ruyisdk-test/ruyi-image-mirror/commit/704874bcf6ff633d419a55bd661a91cd56c33292)
- ruyisdk-test/ruyi-imager-webview 仓库提交 2 个 commit
    - [a91c84a...e1224ef](https://github.com/ruyisdk-test/ruyi-imager-webview/compare/a91c84a4f84841de67aa7e62d925f020bbe146ff...e1224efecf2fce04f0411b0b7d3d09ca67100e11) 1,896 additions and 0 deletions
- ruyisdk-test/ruyi-imager-electron 仓库提交 15 个 commit
    - [b738b96...3385058](https://github.com/ruyisdk-test/ruyi-imager-electron/compare/b738b966840bf9a84017fda14c57fecfd03176f6...3385058d9d420b0d27fc9caa3032e56a34ca370f) 6,347 additions and 0 deletions

#### 7.2 阎明铸

##### 7.2.1 Sail

本月无上游 PR 提交与评审；Ztt 相关模型工作在 ruyisdk fork 上推进（见「其他」）。

##### 7.2.2 Ruyi AI

**buddy-compiler/buddy-mlir**

**PR #1026** — `[ci] Add pytorch 2.15 to the test matrix`  合并
 https://github.com/buddy-compiler/buddy-mlir/pull/1026
- x64 / arm64 / riscv64 测试矩阵加 torch 2.15（Ruyi 索引 riscv64 已有 2.15.0）
- `test_resize_enlarge.py` 由 `aten.resize_` 改为 `aten.resize`：2.15 的 AOT autograd functionalization 拒绝 enlarging view 的 resize_，torch.compile 同样失败，graph 到不了 ResizeOp；矩阵改为 2.15…2.11

**PR #1027** — `[CI] Release LLVM with the NVPTX/AMDGPU targets and lld enabled`  合并
 https://github.com/buddy-compiler/buddy-mlir/pull/1027
- release 的 LLVM 打开 NVPTX / AMDGPU target 并启用 lld，为 Triton 3.9 上游的链接需求铺路
- LLVM cache key 纳入 projects / runtimes / targets 配置哈希，配置变化不会再命中旧缓存

**PR #1060** — `[CI] Build LLVM as a shared library by default` ⛔ 关闭
 https://github.com/buddy-compiler/buddy-mlir/pull/1060
- 试验 `LLVM_BUILD_DYLIB=ON`：opt/llc 92/92 MB → 269 KB/177 KB、libLLVM.so 126 MB；triton 侧 triton-shared-opt / libtriton.so 118/455 MB → 68/396 MB
- 但 Triton 与 libtriton_amd_codegen 都默认静态链接，切动态会冲突，dylib 还会导出 test target 导致下游构建 gtest；结论是成本高于收益，改走 strip debug（#116），开关仍保留并纳入 LLVM_CONFIG_HASH

**PR #1062** — `Build LLVM with dump() support`  合并
 https://github.com/buddy-compiler/buddy-mlir/pull/1062
- tarball 用 `-DLLVM_ENABLE_ASSERTIONS=OFF` 构建，连带关掉了只在该开关或 `LLVM_ENABLE_DUMP` 下才定义的 `dump()` 辅助函数；nightly 1113 起 `libMLIRIR.a` 里 `mlir::Operation::dump()` 等符号消失，Triton 的 debug helper 直接链接失败
- 在 `scripts/release.sh` 补上 `-DLLVM_ENABLE_DUMP=ON`

**PR #1074** — `[ci] Release LLVM with dump() support`  合并
 https://github.com/buddy-compiler/buddy-mlir/pull/1074
- #1062 只覆盖 `llvm-multitarget`，而 nightly 从 `main` 构建，已发布的 tarball 仍缺 `dump()`（`release/v0.1.5` 里只有 `dumpPretty()`）
- 把开关补进发布流程，保证正式 release 与 nightly 行为一致

**PR #1077** — `Pack the LLVM and buddy tarballs with zstd`  合并
 https://github.com/buddy-compiler/buddy-mlir/pull/1077
- riscv64 的 LLVM 安装包 gzip 后 2047 MB，超过 GitHub 单文件 2 GiB 上限，`nightly/v0.1.5.dev20261120` 发布时报 422
- 不改安装内容，只改打包：strip 二进制与共享库、去掉 MLIR Python bindings（wheel 里已有）、LLVM 与 buddy 都改用 `zstd -19 --long=27`；LLVM 1965/2047 MB → 795/840 MB，buddy 257/264 MB → 约 180 MB
- 产物改为 `*.tar.zst`，triton-riscv 的 `setup.sh` 同步支持，落地后需跑一次 `llvm_cache_mode=clean`

**RuyiAI-Stack/triton-riscv**

**PR #98** — `Bump Triton to main (3.9.0)`  合并
 https://github.com/RuyiAI-Stack/triton-riscv/pull/98
- 升到 Triton 3.9.0，删掉全部 6 个补丁（`patches/` 与 `apply_patches.sh`），改用未打补丁的上游 Triton；插件改走 Triton plugin（`backend/__init__.py`）
- 适配 typed MLIR builders；scripts 重构为 `env.sh` / `setup.sh` / `build.sh`；单份 Triton 安装产出单 wheel

**PR #99** — `[ci] Publish a nightly every day and a release at the weekend`  合并
 https://github.com/RuyiAI-Stack/triton-riscv/pull/99
- 每天出 nightly、周末出正式 release
- 测试并行开到 16 进程；V100 上继续加无收益，反而因编译缓存争用变慢

**PR #100** — `[build] Build against the Python stable ABI`  合并
 https://github.com/RuyiAI-Stack/triton-riscv/pull/100
- `TRITON_STABLE_ABI=ON` → cp312-abi3 单 wheel 覆盖 3.12+，发布矩阵从 3 个 Python 版本收成 1 个
- 修 `release.sh` 硬编码 gcc-toolset-14（manylinux 已滚到 15，导致 clang 找不到 crtbeginS.o / -lstdc++），改为先装 clang 再启用所有 toolset

**PR #101** — `[build] Fix the release wheel and the failing checkout cleanup`  合并
 https://github.com/RuyiAI-Stack/triton-riscv/pull/101
- 发布的 wheel 缺 entry_points，运行时报 `0 active drivers ([])`：containers 未设 `TRITON_PLUGIN_DIRS`，copy_externals 为空；release.sh 导出变量并断言 wheel 已注册 triton_shared
- riscv64 上 `actions/checkout@v6` 的 Post Checkout 静默失败，回退到 v4

**PR #102** — `[build] Add AMD support`  合并
 https://github.com/RuyiAI-Stack/triton-riscv/pull/102
- riscv64 上让 AMD 后端可编译：setup.sh 用 `LLVM_SYSPATH` 编 `libtriton_amd_codegen.so`（88 MB），`TRITON_AMD_CODEGEN_PATH` 指向该文件
- 目前只能编译 gfx942，执行仍需 ROCm

**PR #105** — `[docs] Update the README`  合并
 https://github.com/RuyiAI-Stack/triton-riscv/pull/105
- README 改为以 wheel 安装开头（包索引、LLVM 压缩包、单个 `LLVM_SYSPATH` 变量），源码路径收敛到 `make setup`
- quick start 改为展示实际 RVV 反汇编（vsetivli / vle32.v / vfadd.vv / vse32.v）；release wheel 顺带发到包索引，nightly 版本加 `.dev<date>` 后缀

**PR #106** — `[examples] Fix the flaggems suite for the newest torch`  合并
 https://github.com/RuyiAI-Stack/triton-riscv/pull/106
- torch 2.15 下 7 个 flaggems 失败：5 个 test_median 因 build 无 `Tensor.names`，`_has_names` 抛 AttributeError，改为防御式读取；2 个 test_sinh 的 fp16 用 1e-4 容差不可能过（实测 6.6e-4）
- riscv 测试矩阵去掉 torch 2.10

**PR #107** — `[ci] Fix lit test on python3.14`  合并
 https://github.com/RuyiAI-Stack/triton-riscv/pull/107
- README 的二进制安装指向 GitHub releases（包索引还没有 triton / buddy）
- py3.14 下 lit 崩溃：`shutil.which('lit')` 选到 LLVM 树里 module 级调 `main()` 的 lit，Linux 3.14 默认 forkserver 会重新 import 而炸；把构建解释器的 bin 放到 PATH 最前

**PR #108** — `[backend] Activate GPU backend by default` ⛔ 关闭
 https://github.com/RuyiAI-Stack/triton-riscv/pull/108
- 原方案让 riscv64 上 GPU 驱动优先于 CPU 驱动，但 `is_active()` 恒 True，导致同时出现 2 个 active drivers
- 由 Sakura286 的 #110 接管并修正（GPU 驱动优先、AMD codegen 库改由 build.sh 增量构建、`TRITON_AMD_CODEGEN_PATH` 仅在库存在时导出），本 PR 关闭

**PR #109** — `[backend] Rename the plugin to riscv` 🔄 草稿
 https://github.com/RuyiAI-Stack/triton-riscv/pull/109
- `name.conf` 决定安装包名与 entry point，插件原名 `triton.backends.triton_shared`，但 target 报的是 `cpu`、选项已叫 `triton_riscv`；改为 `riscv`，与上游按 target family 命名（nvidia / amd）的做法对齐
- `TRITON_DEFAULT_BACKEND=triton_shared` → `riscv`；工具名仍是 triton-shared-opt，C++ 侧不动；顺带修 60 个文件里的 19 处 ruff 违规

**PR #103** — `[docs] Add Tutorials` 🔄 草稿
 https://github.com/RuyiAI-Stack/triton-riscv/pull/103
- 新增两个 notebook（RVV 向量化、SpacemiT IME matmul）与跑 tutorials 的 CI

**PR #111** — `[ci] Fix release script`  合并
 https://github.com/RuyiAI-Stack/triton-riscv/pull/111
- `release.sh` 删 riscv64 AMD 段时按首个 `scripts/build.sh` 切，把引号切坏，报 `unexpected EOF`
- `checkout@v4` / `setup-python@v5` 被 GitHub 强制 Node24 后 post step 静默失败（3833 个测试全过仍判红），升到 v7

**PR #112** — `[docs] The AMD GPU backend needs a torch with ROCm`  合并
 https://github.com/RuyiAI-Stack/triton-riscv/pull/112
- AMD 后端靠 `torch.version.hip` 激活；riscv64 包索引目前只有 CPU-only torch，所以 RX 7900 XTX 上也只能回落到 CPU

**PR #113** — `[ci] Set GITHUB_TOKEN before build triton`  合并
 https://github.com/RuyiAI-Stack/triton-riscv/pull/113
- 自建 riscv64 runner 匿名 git 401，FetchContent 拉 googletest 失败；抽出 `scripts/_git-auth.sh`，CI 与 release.sh 共用，无 token 时 no-op

**PR #116** — `[build] Strip the bundled tools completely`  合并
 https://github.com/RuyiAI-Stack/triton-riscv/pull/116
- `--strip-unneeded` 仍保留 debug 段，triton-shared-opt 有 407 MB；改 `--strip-all` 后 118 MB，整包约 970 MB → 576 MB（-40%）
- 否决了用 buddy-llc 替代 llc 的方案（不退出进程）

**PR #124** — `[test] buddy nightly 1113 on top of the decoupling` ⛔ 关闭
 https://github.com/RuyiAI-Stack/triton-riscv/pull/124
- 验证 #123 的解耦结论：`buddy-hash.txt` 切到 nightly 1113、`llvm-hash.txt` 留在 1103，确认 buddy 升级不再牵动 Triton 构建
- 跑通后关闭，结论并入 #123，不留重复分支

**PR #125** — `[build] Strip the copies the wheel actually packages`  合并
 https://github.com/RuyiAI-Stack/triton-riscv/pull/125
- wheel 仍有约 500 MB，因为 `release.sh` 的 strip 打在 wheel 不打包的路径上：triton-shared-opt 在 `backend/bin`（打包的是 cmake POST_BUILD 复制到 `build/wheel-staging` 的那份，398 MB）、libtriton.so 在 `python/triton/_C`（`bdist_wheel` 复制 `build/lib` 那份，442 MB）、libtriton_amd_codegen.so 在 `amd/lib` 与 `amd/codegen/build` 各一份（84 MB×2）
- 改为对每份实际打包的副本都 strip、删掉重复的 cmake build 树、strip 不生效时直接报错，并在发布前校验体积防止回归

**PR #123** — `[deps] Bump triton buddy and llvm`  合并
 https://github.com/RuyiAI-Stack/triton-riscv/pull/123
- 后端与 buddy 的 LLVM 彻底解耦：CPU 后端不再把 MLIR 及其 LLVM 链进 `libtriton.so`（`-DTRITON_SHARED_BUILD_CPU_BACKEND=OFF`），新增 `llvm-hash.txt` 单独 pin Triton 所需的 LLVM，`buddy-opt` / `buddy-llc` 等只以独立进程、文本 IR 的方式参与
- RISC-V 补丁不再需要进 Triton 的 LLVM；收尾阶段接入 zstd 工具链包、manylinux 镜像按 digest pin、AMD codegen 并行编译、lowering 时丢弃 `tt.annotate`、deallocation 前先提升 buffer

**triton-lang/triton**

**PR #12599** — `[Frontend] Add tl.asin, tl.acos, tl.atan and tl.atan2` ⛔ 关闭
 https://github.com/triton-lang/triton/pull/12599
- 为 Triton 前端补反三角函数；ThomasRaoux 表示 libdevice 已覆盖，暂不做一等公民，提出 20 分钟后关闭

##### 7.2.3 其他

- ruyisdk/sail-riscv `ztt` 分支 11/12 重推：Ztt 模型改为手写源码，去掉 configure 时从 manual-main/instructions.json 生成编码的 Ruby 生成器，改为提交产物并加 `check_manual_sync.py --strict` 校验；领先 master 61、落后 21，共 300 文件，仍未开 PR。isa-sim 侧无新提交
- 评审并合并 Sakura286 的 triton-riscv #110（riscv64 上 GPU 驱动优先于 CPU 驱动，修正 2 个 active drivers 的问题）
- 厂商合作开发工作

#### 7.3 张馥媛

##### 7.3.1 RuyiSDK 示例代码库建设

- Ruyi 示例文档库：
	- 仓库：[ruyisdk/board-docs](https://github.com/ruyisdk/board-docs)
	- 开发板示例文档扩充：
		- SpacemiT V100-C2201：新增中英文板卡概述、HelloWorld 与 CoreMark 示例，覆盖 Ubuntu 26.04 下 Ruyi GCC、LLVM 的环境准备、编译和运行；两套工具链均完成板端 HelloWorld 输出及 CoreMark CRC 校验，并补齐中英文开发板矩阵入口，见 [PR #58](https://github.com/ruyisdk/board-docs/pull/58)。
		- Milk-V Jupiter2：新增 ONNX Runtime 中文示例，整理模型获取、Python 与 C++ 推理、SpaceMIT Execution Provider 与 CPU 的结果对照及性能测试步骤，见 [PR #57](https://github.com/ruyisdk/board-docs/pull/57)。
		- Milk-V Jupiter2：新增 YOLOv8 中文示例，覆盖模型与测试图片准备、RuyiSDK 编译环境、推理引擎链接、图片目标检测和性能测试，见 [PR #59](https://github.com/ruyisdk/board-docs/pull/59)。
		- K3 Pico-ITX：新增四份中文示例，整理 Bianbu 4.0.7 下的依赖安装、Ruyi GCC 编译、运行命令与结果，见 [PR #61](https://github.com/ruyisdk/board-docs/pull/61)。
			- ResNet50 图片分类：编译 Vision 组件与 C++ 示例，使用 SpaceMIT Execution Provider 输出图片前五个类别及置信度。
			- Silero VAD 语音活动检测：编译并运行 CPU 推理示例，补充模型准备、依赖链接及运行结果。
			- OpenBLAS SGEMM：编译测试程序并链接厂商数学库，校验矩阵乘法结果，记录单线程耗时与吞吐率。
			- SpineRuntime 多核任务执行：显式选择 K3 后端，完成八个任务的执行、同步与平方结果校验。
	- 文档维护：将 85 份教程中的 Ruyi 安装命令统一为 `stable/latest` 固定下载链接，同步调整文件名、中英文贡献指南与文档模板，见 [PR #60](https://github.com/ruyisdk/board-docs/pull/60)。
- board-docs-frontend：
	- 项目仓库：[DuoQilai/board-docs-frontend](https://github.com/DuoQilai/board-docs-frontend)
	- 在线站点：[中文入口](https://boards.ruyisdk.org/)；[英文入口](https://boards.ruyisdk.org/en/)
	- 接入 CoM260 Kit 第 16—17 章 Nav2 架构与全局代价地图的教案、实验及章节导航，见 [PR #17](https://github.com/DuoQilai/board-docs-frontend/pull/17)。
	- 接入第 18—19 章全局与局部路径规划课程，改为按课程清单确定展示范围，见 [PR #19](https://github.com/DuoQilai/board-docs-frontend/pull/19)。
	- 接入第 20—21 章行为树、恢复行为与视觉 SLAM 课程，支持无独立实验的章节、共用实验链接定位及 Markdown 标题锚点，见 [PR #20](https://github.com/DuoQilai/board-docs-frontend/pull/20)。
	- 同步第 22—23 章多传感器融合 SLAM 与导航综合实训，补齐课程页面和实验入口，见 [Commit 66b7900](https://github.com/DuoQilai/board-docs-frontend/commit/66b7900128889d1acb63e923222709cf42efba6d)。
	- 校正课程子模块记录的提交，恢复课程内容同步，见 [PR #18](https://github.com/DuoQilai/board-docs-frontend/pull/18)。
	- 为示例页面增加右键事件上报，向父 WebView 传递指针位置与选中文本，供 VS Code 插件接入右键菜单，见 [PR #21](https://github.com/DuoQilai/board-docs-frontend/pull/21)。

##### 7.3.2 RISC-V Support Matrix

- 仓库：[ruyisdk/support-matrix](https://github.com/ruyisdk/support-matrix)
- 操作系统支持报告更新：
	- LicheePi 4A：将 RevyOS 中英文报告更新至 20260504，在 8 GB 内存／32 GB eMMC 板卡完成刷写、串口登录、有线 SSH 与 Xfce 桌面验证，更新系统信息、录屏及桌面截图，见 [PR #413](https://github.com/ruyisdk/support-matrix/pull/413)。
	- CanMV K230：更新 Linux + RT-Smart SDK v2.0 中英文报告，补充当前镜像、硬件信息、解压刷写步骤、串口运行记录及录屏；新增 RT-Smart Only 中英文报告，记录 2026-11-25 每日构建的启动、shell 交互、SmartIPC 启动及首次 Wi-Fi 探测现象，见 [PR #415](https://github.com/ruyisdk/support-matrix/pull/415)。
	- BPI-F3：将 Armbian Noble 中英文报告更新至 26.11.3，补充 Ubuntu 24.04 Minimal 镜像、6.18.65 内核、SD 卡刷写、串口登录、系统运行状态及录屏，见 [PR #416](https://github.com/ruyisdk/support-matrix/pull/416)。
	- BPI-F3：更新 openKylin 2.0-SP2 与 openEuler 25.09 中英文报告，补充串口登录、HDMI 桌面、系统信息、录屏和截图；整理 openEuler Xfce 安装步骤，并记录软件重启进入下载模式、断电重新上电恢复启动的现象，见 [PR #417](https://github.com/ruyisdk/support-matrix/pull/417)。
- 构建维护：修复系统依赖下载失败后 Cairo 缺失的问题，改为直接安装依赖并提前检查 Cairo，完成中英文支持矩阵表格生成验证，见 [PR #414](https://github.com/ruyisdk/support-matrix/pull/414)。

##### 7.3.3 RISC-V ROS2 机器人操作系统编程课程

- 项目仓库：[ROS2_RISCV](https://gitee.com/yunxiangluo/ROS2_RISCV)；[GitHub 镜像](https://github.com/DuoQilai/ROS2_RISCV)
- CoM260 Kit 课程移植与验证：完成第 16—23 章 C++17 教学示例、教案、实验手册及配套素材，采用 COM260 板端运行与 x86 Gazebo／RViz 仿真联动验证。
	- 第 16—17 章：完成 Nav2 架构、导航客户端、行为树及全局代价地图示例；验证多目标导航、取消停车、障碍标记与清除、膨胀层参数调整，补充双端构建、终端记录和连续录像，见 [PR !9](https://gitee.com/yunxiangluo/ROS2_RISCV/pulls/9)。
	- 第 18—19 章：完成 Dijkstra、A* 等全局规划及 DWB、RPP、MPPI 局部控制示例，验证规划器对照、箱体避让、走廊通行及异常停止；补齐共用 Nav2 实验的六个练习，并修复 RViz 关闭时的异常退出，见 [PR !10](https://gitee.com/yunxiangluo/ROS2_RISCV/pulls/10)。
	- 第 20—21 章：完成行为树、恢复动作、三车调度与视觉 SLAM 教案及 C++ 示例；验证旋转、后退、取消停车、RGB-D 仿真建图，以及 ORB-SLAM3、DSO、VINS-Mono、LVI-SAM 的板端运行，整理公开录包回放、轨迹评估与配套视频；相机输入采用仿真或数据集，见 [PR !11](https://gitee.com/yunxiangluo/ROS2_RISCV/pulls/11)。
	- 第 22—23 章：完成多传感器时间同步、IMU 预积分、EKF 融合、Cartographer 建图与导航综合实训；验证地图保存和处理、四目标导航、两轮巡逻、三车调度及自动探索，补充 RGB-D 仿真、录包回放、截图和连续录像，并完善 Nav2 操作说明，见 [PR !12](https://gitee.com/yunxiangluo/ROS2_RISCV/pulls/12)。
- 课程清单维护：补齐第 16—17 章 RISC-V 与 x86 版本的教案、实验映射，见 [PR #5](https://github.com/DuoQilai/ROS2_RISCV/pull/5)。

##### 7.3.4 其他

- 开发板测试素材：新增 V100-C2201 的 GCC、LLVM 编译器测试条目，整理 HelloWorld、CoreMark 测试脚本、终端录制、视频与结果截图，更新测试总表，见 [PR #9](https://github.com/DuoQilai/asciinema/pull/9)。
- RuyiSDK 双周报材料：
	- 补充第 80 期支持矩阵、P550 与 Jupiter2 示例，以及 CoM260 Kit、K3 Pico-ITX 课程入口进展，见 [PR #398](https://github.com/ruyisdk/wechat-articles/pull/398)。
	- 补充第 81 期 LicheePi 4A 测试报告、Jupiter2 ONNX Runtime、V100-C2201 示例及 CoM260 Kit 第 16—19 章课程进展，见 [PR #408](https://github.com/ruyisdk/wechat-articles/pull/408)。
- 产出统计材料：整理六名实习生 2025 年 12 月至 2026 年 10 月的 174 项相关产出，核对 PR、月报、测试报告、课程和演示素材的链接与归属，完成去重及统计表整理。
- 年度总结材料：整理 2025 年 12 月 1 日至 2026 年 11 月 30 日的 RuyiSDK 生态与课程建设年度工作总结，汇总项目成果与产出数据，形成精简文字稿和文档。
