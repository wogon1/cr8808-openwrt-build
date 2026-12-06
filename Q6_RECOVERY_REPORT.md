# CR8808 Q6/WCSS 恢复改动报告

## 范围与基线

- 独立分支：`fix/cr8808-q6-wcss-recovery`；`main` 保持在 `b522bdb7a52b0ad2eae747da744fa4ca8bc6303e`。
- OpenWrt 源码：`hzyitc/openwrt-redmi-ax3000` 的 `ipq50xx-mainline-kernel-5.15-openwrt-23.05` 分支，固定提交 `6faaa1504fd5c5ca34f61b22ab07851907604c59`，目标内核 5.15。ath11k 来自该树的 backports 6.1.24。
- 参考：[ADCDS Issue #15](https://github.com/ADCDS/openwrt-xiaomi-ax3000t-rd03v2/issues/15) 和 [OpenWrt ath11k PR #24578](https://github.com/openwrt/openwrt/pull/24578)。这些案例使用其他内核和 backports 版本，本次补丁依据上述 5.15 树的实际代码编写。

## 核查结果与修复

1. **SSR-ACK 已存在。** 上游树的 `811-qcom-smp2p-add-subsystem-ack-support.patch` 实现应答，`823-arm64-dts-qcom-ipq5018-Add-Wifi-node.patch` 已在 IPQ5018 `master-kernel` 节点设置 `qcom,smp2p-feature-ssr-ack`。本分支不新增或复制它们；Actions 在复制新补丁前检查这两个前提。
2. **SMP2P 缓存导致第二次启动漏报 ready。** 新的 826 补丁提供按远端 PID 清除 `last_value` 的接口。Q6 仍在复位中时，825 补丁在 `qcom_scm_pas_auth_and_reset()` 前清除 PID 1 的缓存；先用 `synchronize_irq()` 等待已有的 SMP2P 处理结束。实例列表有互斥保护，并在移除时注销。
3. **Q6/用户 PD 失败路径。** 825 补丁检查 `qcom_q6v5_prepare()` 结果；认证或启动失败时执行必要的 PAS 关闭和 `qcom_q6v5_unprepare()`。根 PD 正常停止改用 `qcom_scm_pas_shutdown()`。根 PD 已崩溃时，用户 PD 不再等待已经消失的固件响应；即使停止握手或用户 PD 关电失败，也释放其根 PD 启动引用。用户 PD 加载或启动失败时也释放该引用。根 PD 等待 ready 的上限为 10 秒。
4. **ath11k 崩溃恢复中断。** 950 补丁在释放 datapath/SRNG 前停用并同步 CE 中断；为 IPQ5018 AHB 和 QCN6122 的 HIF ops 接入对应操作。QCN6122 的 PCIC CE 启停使用已有标志避免崩溃路径及随后 `hif_stop()` 重复停用导致 IRQ 深度失衡。原有外部 IRQ 停用位置保持不变。

## 未改动的构建输入

原有 `CONFIG_TARGET_ipq50xx_arm_DEVICE_redmi_ax3000`、设备 DTS、UBI 分区布局、OpenClash 源码拉取和全部 `.config` 选项均未修改。固件仅作为 GitHub Actions 产物，**不自动刷机**。

## 验证记录

- 已在固定上游源码的 `qcom_q6v5_mpd.c`、已应用 811 的 Linux 5.15 `smp2p.c`/`smem_state.h` 和已应用现有 ath11k 补丁的 backports 6.1.24 源码上分别运行补丁干跑；三份新增补丁均可应用。
- 已检查仓库 diff 与空白错误；工作流的设备和 OpenClash 配置块未改。
- GitHub Actions：待分支推送后记录运行结果和候选固件。编译通过只证明补丁可构建，实际自动恢复仍需设备上的固件 assert、无线重启和长时间运行验证；本任务不对设备执行这些操作。
