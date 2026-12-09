ARM64FaceID
给不支持 Windows Hello 人脸解锁的 ARM 架构 Windows 电脑，加上人脸解锁功能。
很多 ARM 版 Windows 平板（例如骁龙 850 时代的二合一设备）没有配备红外摄像头，因此系统里的「人脸登录」选项一直是灰的。这个项目用普通摄像头 + 本地人脸比对，实现了类似的效果：锁屏或唤醒时自动识别人脸，匹配成功即解锁。
本项目与微软无关，也不是 Windows Hello 的官方实现，安全性低于带红外摄像头的硬件方案。请只在自己的设备上使用。

功能
人脸解锁：锁屏 / 唤醒后自动抓拍并比对，匹配成功即解锁，无需输入密码或 PIN
图形控制面板：开关、自动解锁、识别灵敏度、状态显示，全部在一个窗口里完成
本地运行：人脸数据只保存在本机，不上传任何服务器
原生 ARM64：不依赖任何转译层，在 ARM 设备上直接运行

支持的设备
已在以下环境验证：
项目说明机型
华为 MateBook E 2019（Snapdragon 850）
系统
Windows 11 Build 26300
架构
ARM64

理论上其他 Windows on ARM 设备也可以使用，但没有实测。如果你在自己的设备上跑通了，欢迎提 Issue 告诉我机型和系统版本。
安装到本仓库的 Releases 页面下载 人脸解锁面板.zip
解压到任意目录（建议放在 D:\ 或 C:\Tools\，路径中不要有中文或空格）
双击 启动面板.bat 打开控制面板
按面板提示录入人脸，然后开启开关
首次运行如果被系统拦截，请右键 → 属性 → 勾选「解除锁定」后再运行使用说明
打开控制面板，点击「录入」，对着摄像头保持正脸约 2 秒
录入成功后，打开「启用人脸解锁」开关
建议同时打开「自动解锁」，这样唤醒屏幕后会自动识别，不用再点按钮
识别灵敏度建议保持默认；如果经常识别失败，可以调低一点
如果下载的是不带面板的就双击0-install.bat

工作原理
摄像头取流 → 抓拍一帧 → 提取人脸特征 → 与本地特征库比对 → 相似度超过阈值 → 解锁
特征库以文件形式保存在本机，删除该文件即等于清除所有已录入的人脸。

已知限制
依赖环境光：暗光、逆光环境下识别率明显下降
安全性有限：普通摄像头可以被照片或视频欺骗，不建议用于高安全场景
系统更新可能影响：Windows 大版本更新后，如果解锁失效，重新录入一次人脸即可
需要摄像头可用：如果摄像头被其他程序占用（例如正在视频会议），解锁会失败

隐私说明
所有计算都在本机完成，不联网、不上传
人脸特征保存在本机，卸载时删除程序目录即可彻底清除

反馈
遇到问题请提 Issue，并附上：机型、系统版本、以及控制面板里的日志内容。

English
ARM64FaceID adds face unlock to Windows-on-ARM devices that ship without an infrared camera, so the built-in Windows Hello face option stays unavailable.
It captures a frame from the regular webcam, extracts facial features and compares them against a locally stored template — no cloud, no network.
Features
Face unlock on lock screen / wake
A single control panel for on/off, auto-unlock and sensitivity
Fully local processing — nothing leaves your machine
Native ARM64 build, no emulation layer
Verified on: Huawei MateBook E 2019 (Snapdragon 850), Windows 11 Build 26300.
Install
Download 人脸解锁面板.zip from the Releases page
Extract it to a path without spaces or non-ASCII characters
Run FaceCP.exe, enrol your face, then enable the switch
Limitations
Accuracy drops in low light or backlight
A regular webcam can be spoofed by a photo or video — do not rely on it for high-security scenarios
Major Windows updates may require re-enrolling your face
Privacy: everything runs on-device. Delete the program folder to remove all stored data.
