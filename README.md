# Minecraft-MITE-UI-Launcher

MITE 打破一切 UI 界面 + 启动器（Windows）。基于 Axolotl Launcher v1.11.6
（commit 896117e2e92e22a807bd809aa15a8e2e14c5ae7e），GPL-3.0-only。

界面外观按 RVC-Cloud-UI 的 cpp-ui PanelUI 在现有 Vue 前端复刻（路子甲），
保留美西螈功能（商店保留；赞助、游玩洞察、每日挑战去掉），
自动更新保留但断开官方更新源，第一版账号只留离线，
新增 MITE 专用服页（启动/正常停止/视距上限 31/控制台日志/游戏入口）。

本仓库以补丁形式保存改动：`patches/mite-launcher.patch` 应用于上游
v1.11.6 固定 commit，子模块 cubiomes / blockbench 用上游该 commit
记录的固定版本。构建见 `.github/workflows/build-windows.yml`
（只构建 Windows x64 免安装包并 upload-artifact，不发布 Release）。

不包含专用服 jar、世界存档、客户端 jar 或密钥。
构建成功不等于界面和启动已经验证。
