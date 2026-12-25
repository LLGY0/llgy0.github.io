---
title: 电脑
description: 电脑笔记
---

# 概念
## 恺撒密码（英语：Caesar cipher）
或称恺撒加密、恺撒变换、变换加密，是一种最简单且最广为人知的加密技术。它是一种替换加密的技术，明文中的所有字母都在字母表上向后（或向前）按照一个固定数目进行偏移后被替换成密文。例如，当偏移量是3的时候，所有的字母A将被替换成D，B变成E，以此类推。这个加密方法是以罗马共和时期恺撒的名字命名的，当年恺撒曾用此方法与其将军们进行联系。

# 散装知识
## 磁盘分区类型
FAT16：老旧，最大分区约2GB，最大文件2GB  
FAT32：兼容性最广，最大分区约128GB，最大文件4GB，无日志/权限功能；适合老设备和小文件交换  
exFAT：没有4GB限制，Windows/macOS都能用，适合U盘、SD卡存大文件；但无日志和权限控制  
NTFS：Windows默认，最大分区约2TB，最大文件2TB，支持日志、权限、加密，容量几乎不限；跨平台写入差，不建议用于U盘  
ext4：Linux默认，稳定、性能好、容量大；Windows/macOS不能原生读写  
APFS：苹果默认，针对SSD优化，支持加密、快照、空间共享；主要限苹果生态  
## USB接口颜色含义
白色：官方标准，对应USB 1.x，速度极慢（1.5–12 Mbps），已基本淘汰。
黑色：官方标准，对应USB 2.0，理论速度480 Mbps，最常见，多用于键鼠等低速设备。
蓝色：官方标准，对应USB 3.0/3.1及之后，速度5 Gbps起，常标有“SS”字样，用于高速U盘、移动硬盘。
蓝绿色/浅绿色：常对应USB 3.1，速度可达10 Gbps，部分支持PD快充。
红色：常对应USB 3.2 Gen 2，速度可达20 Gbps，部分支持关机充电。
黄色：强调“关机充电”功能，即使设备关机也能输出电力，常见于笔记本或显示器接口。
绿色：常见于支持高通QC快充的充电器接口。
紫色：常见于华为SuperCharge快充充电器，支持40W及以上功率。
橙色：多用于支持PD快充的充电器接口，也常见于华为6A充电线。
## 快捷键与命令
Ctrl类：
Ctrl+A 全选；Ctrl+X 剪切；Ctrl+C 复制；Ctrl+X 剪切；Ctrl+V 粘贴；Ctrl+Z 撤销；
Ctrl+Y 恢复撤销操作；Ctrl+P 打印设置；Ctrl+S 保存；Crtl+D 删除；
Ctrl+滚轮 调节页面比例或者图标大小；Crtl+Shift+Esc 任务管理器；
Ctrl+小键盘'+' 　页面放大10%；Ctrl+小键盘'-'   页面缩小10%；

Win类：
Win+D 显示桌面；Win+E 打开我的电脑；Win+F 搜索；Win+R 运行；Win+L 锁定/切换用户；
Win+I 打开设置；Win+P 投影；Win+V 剪贴板；Win+分号 调出Emoji；
Win+各种方向键 最大化/最小化；Win+Home 除了当前窗口，其他都最小化；

F类：
F2 重命名；Alt+F4 关闭；F5刷新；F11 最大化/还原；

Alt类：
Alt+Tab 切换应用；Alt+F4 关闭；Alt+Enter 显示属性；Alt+P 预览；
Alt+各种方向键 切换目录；Alt+Printscreen 活动窗口截图；

其他：
Crtl+Shift+Tab 切换选项/切换视图；Printscreen 整块屏幕截图；

常见命令：
ipconfig；netsh；ping；net user；shutdown；
services.msc；regedit；mstsc；msconfig；
1. gpedit.msc-----组策略 
3. Nslookup-------IP地址侦测器 
4. explorer-------打开资源管理器 
5. logoff---------注销命令 
6. tsshutdn-------60秒倒计时关机命令 
7. lusrmgr.msc----本机用户和组 
8. services.msc--- 
9. oobe/msoobe /a----检查XP是否激活 
10. notepad--------打开记事本 
11. cleanmgr-------垃圾整理 
12. net start messenger----开始信使服务 
13. compmgmt.msc---计算机管理 
14. net stop messenger-----停止信使服务 
15. conf-----------启动netmeeting 
16. dvdplay--------DVD播放器 
17. charmap--------启动字符映射表 
18. diskmgmt.msc---磁盘管理实用程序 
19. calc-----------启动计算器 
20. dfrg.msc-------磁盘碎片整理程序 
21. chkdsk.exe-----Chkdsk磁盘检查 
22. devmgmt.msc--- 设备管理器 
23. regsvr32 /u *.dll----停止dll文件运行 
24. drwtsn32------ 系统医生 
25. rononce -p ----15秒关机 
26. dxdiag---------检查DirectX信息 
28. Msconfig.exe---系统配置实用程序 
30. mem.exe--------显示内存使用情况 
31. regedit.exe----注册表 
32. winchat--------XP自带局域网聊天 
33. progman--------程序管理器 
34. winmsd---------系统信息 
35. perfmon.msc----计算机性能监测程序 
36. winver---------检查Windows版本 
37. sfc /scannow-----扫描错误并复原 
38. taskmgr-----任务管理器（2000／xp／2003 
39. winver---------检查Windows版本 
40. wmimgmt.msc----打开windows管理体系结构(WMI) 
41. wupdmgr--------windows更新程序 
42. wscript--------windows脚本宿主设置 
43. write----------写字板 
44. winmsd---------系统信息 
45. wiaacmgr-------扫描仪和照相机向导 
46. winchat--------XP自带局域网聊天 
47. mem.exe--------显示内存使用情况 
48. Msconfig.exe---系统配置实用程序 
49. mplayer2-------简易widnows media player 
50. mspaint--------画图板 
51. mstsc----------远程桌面连接 
52. mplayer2-------媒体播放机 
53. magnify--------放大镜实用程序 
54. mmc------------打开控制台 
55. mobsync--------同步命令 
56. dxdiag---------检查DirectX信息 
57. drwtsn32------ 系统医生 
58. devmgmt.msc--- 设备管理器 
59. dfrg.msc-------磁盘碎片整理程序 
60. diskmgmt.msc---磁盘管理实用程序 
61. dcomcnfg-------打开系统组件服务 
62. ddeshare-------打开DDE共享设置 
64. net stop messenger-----停止信使服务 
65. net start messenger----开始信使服务 
66. notepad--------打开记事本 
67. nslookup-------网络管理的工具向导 
68. ntbackup-------系统备份和还原 
69. narrator-------屏幕“讲述人” 
70. ntmsmgr.msc----移动存储管理器 
71. ntmsoprq.msc---移动存储管理员操作请求 
72. netstat -an----(TC)命令检查接口 
73. syncapp--------创建一个公文包 
74. sysedit--------系统配置编辑器 
75. sigverif-------文件签名验证程序 
76. sndrec32-------录音机 
77. shrpubw--------创建共享文件夹 
78. secpol.msc-----本地安全策略 
79. syskey---------系统加密，一旦加密就不能解开，保护windows xp系统的双重密码 
80. services.msc---本地服务设置 
81. Sndvol32-------音量控制程序 
82. sfc.exe--------系统文件检查器 
83. sfc /scannow---windows文件保护 
85. tourstart------xp简介（安装完成后出现的漫游xp程序） 
86. taskmgr--------任务管理器 
87. eventvwr-------事件查看器 
88. eudcedit-------造字程序 
89. explorer-------打开资源管理器 
90. packager-------对象包装程序 
91. perfmon.msc----计算机性能监测程序 
92. progman--------程序管理器 
93. regedit.exe----注册表 
94. rsop.msc-------组策略结果集 
95. regedt32-------注册表编辑器 
97. regsvr32 /u *.dll----停止dll文件运行 
98. regsvr32 /u zipfldr.dll------取消ZIP支持 
99. cmd.exe--------CMD命令提示符 
100. chkdsk.exe-----Chkdsk磁盘检查 
101. certmgr.msc----证书管理实用程序 
102. calc-----------启动计算器 
103. charmap--------启动字符映射表 
104. cliconfg-------SQL SERVER 客户端网络实用程序 
105. Clipbrd--------剪贴板查看器 
106. conf-----------启动netmeeting 
107. compmgmt.msc---计算机管理 
108. cleanmgr-------垃圾整理 
109. ciadv.msc------索引服务程序 
110. osk------------打开屏幕键盘 
111. odbcad32-------ODBC数据源管理器 
112. oobe/msoobe /a----检查XP是否激活 
113. lusrmgr.msc----本机用户和组 
114. logoff---------注销命令 
115. iexpress-------木马捆绑工具，系统自带 
116. Nslookup-------IP地址侦测器 
117. fsmgmt.msc-----共享文件夹管理器 
118. utilman--------辅助工具管理器 
## 常见封装与编码对照表
MP4：视频 H.264/H.265/AV1；音频 AAC/MP3。经典：H.264 + AAC。
MKV：视频 H.264/H.265/AV1；音频 AAC/FLAC/Opus。经典：H.264 + AAC。
WebM：视频 VP8/VP9/AV1；音频 Vorbis/Opus。经典：VP9 + Opus。
AVI：视频 Xvid/DivX/H.264；音频 MP3/AC3。经典：Xvid + MP3。
MOV：视频 H.264/H.265/ProRes；音频 AAC/PCM。经典：ProRes + PCM。
FLV：视频 H.264/H.263；音频 AAC/MP3。经典：H.264 + AAC。
TS：视频 H.264/H.265；音频 AAC/AC3。经典：H.264 + AAC。
3GP：视频 H.263/H.264；音频 AAC/AMR。
音频：MP3=MP3；M4A/AAC=AAC；FLAC=FLAC；OGG=Vorbis/Opus。
## Solid Compression（固实压缩）
Solid Compression是一种多文件的数据压缩方式，其中所有未被压缩的文件是一个整体，视为一个独立的data block。这样的文件称为solid archive。7z、RAR压缩格式和tar-based格式都支持Solid Compression。但是ZIP压缩不支持，因为ZIP存储分立的压缩文件  
文件压缩格式通常包括：压缩（compression）和打包（archiving）。对于多文件的情况，可以用两种不同的方式组合压缩和打包过程：1. 先单独压缩每个文件，然后打包成一个独立的文件2. 先打包成一个独立的文件，然后再进行压缩（Solid Compression）ZIP可以使用第1种方式实现Solid Compression的效果。在Unix中，压缩和打包是两个分立的过程，以下是一个例子：- compressing individual files and then archiving would be a tar of gzip’ed files – this is very uncommon, while- archiving via tar and then compressing yields a compressed archive: a .tar.gz – and this is solid compression  
Solid Compression的优缺点：优点：对于所有文件都很相似的情况（相同的文件格式等），Solid Compression的压缩率更高打包很多小文件时更加高效。缺点：使用Solid Compression后，如果要从压缩包中提取出某一个文件，则需要处理所有的文件才能实现。因此，修改Solid Archive会比较慢和不方便。但是最新版的7-zip中可以设置solid block size，修改压缩文件相对比较简单。使用Solid Compression，一旦压缩文件有一点损坏，可能导致压缩包里面的所有文件都无法使用   

# 经典案例与项目
## 磁盘断电导致的磁盘错误问题
cmd下运行   
```bash
    chkdsk e: /f
```    
## 视频加密
光栅加密：https://www.bilibili.com/video/BV1SM4y187uq  
钢4加密：https://www.bilibili.com/video/BV1Az4y1z7Jy  
## 看视频帧率
预装ffmpeg，cmd里输入  
```bash
    ffprobe -v error -select_streams v:0 -show_entries stream=r_frame_rate,avg_frame_rate -of default=noprint_wrappers=1 "视频文件名"
``` 
## 3Ds max 插件清单
Xsmaterial  
Vray 5  
Maxtoa for 3dmax  
Frost 2.3.0  
Phoenix FD for 3dmax  
## 老旧网站要求IE浏览器
在 Windows 11，以及最新的Windows 10 中，IE 已被移出系统。在这种情况下，如果网站要求使用 IE 浏览器，你可以尝试使用 Edge 的「IE 模式」。具体来说，你需要首先打开 Edge 并进入「设置」(右上角【·】→【设置】)，然后选择【默认浏览器】，将「允许在 Internet Explorer 模式下重新加载网站」设置为【允许】，然后单击「Internet Explorer 模式页面」右侧的【添加页面】，将需要打开页面的网址填入其中，再单击【添加】
## 修复移动硬盘文件系统逻辑损坏（异常拔盘导致目录丢失）
CMD：chkdsk F: /f （盘符替换为你的移动硬盘）
## chrome 浏览器删除托管
卸载罪魁祸首软件后删掉注册表里 HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Google\Chrome 里的 EnabledPlugins 文件夹后重启 chrome
## 图片改后缀
把图片后缀改了：ren *.pdg *.jpg
## PPT改导出图片dpi
Regedit——\HKEY_CURRENT_USER\Software\Microsoft\Office\16.0\PowerPoint\Options——右击新建，选择DWORD (32 位)值(D)——命名“ExportBitmapResolution”——进行修改分辨率为600，选择十进制
## 需要让pdf变无法编辑
参考：https://www.bilibili.com/video/BV1Bf4y1S7yf/  
在pdf编辑器内添加空白背景，之后印刷制作→拼合器预览→“线状图和文本分辨率”改为2400dpi，将所有文本和描边转为轮廓，点击应用，再点击确定。
## 文件夹完整性级别恢复
Powershell:    icacls "你的Steam安装路径" /setintegritylevel "(OI)(CI)Medium" /C
## windows 查看u盘拔插记录
按下 Win + R 键，输入 eventvwr.msc 并回车，打开事件查看器  
在左侧导航栏中，依次展开：应用程序和服务日志 → Microsoft → Windows → DriverFrameworks-UserMode  
点击下方的 Operational 日志。如果该日志未启用，右键点击它选择“启用日志”  
启用后，右侧列表中会记录USB设备的活动。关键的事件ID及其含义如下：2003：U盘插入（系统加载驱动）；2102：U盘拔出（设备断开连接）  
其他相关事件ID还包括：2004, 2006, 2010, 2100, 2101, 2105, 2106  
你可以点击“筛选当前日志”，在“事件ID”框中输入 2003, 2102（用逗号分隔），快速筛选出所有插拔记录  
双击某个事件，在“常规”选项卡的详细信息中，可以找到设备名称、序列号等，据此判断是哪一次插拔  
重要限制：此日志默认是关闭的，只能记录你“启用日志”之后发生的U盘插拔事件，无法追溯启用之前的历史记录  




