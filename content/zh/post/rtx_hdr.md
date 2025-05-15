+++
title = '画面提升利器 N卡用户如何为游戏/视频开启RTX'
date = 2025-05-07T12:59:52+08:00
draft = false
featured_image = ""
toc = true
post_content_classes = "BlinkMacSystemFont bg-near-white"
+++

适用于使用30系及以上N卡、hdr显示设备（峰值亮度最好在500nit以上）的用户

2024年初，NVIDIA为30系及以上N卡用户提供了AI视频HDR功能，即RTX HDR，可以为浏览器视频提供效果很不错的HDR画面。更新驱动后，只需要在NVIDIA控制面板勾选相应选项即可启用：

{{< image src="/img/jrqz/post/rtx_hdr/nvidia_control_pannel.png">}}

这样，系统开启hdr（windows如果安装了game bar，可以通过win+alt+B快捷键开启/关闭hdr，前提是显示器支持hdr信号）之后， 看网页视频就有了不错的hdr显示效果了

既然如此，很自然会想到是不是可以为不支持HDR的游戏/本地视频也应用上RTX HDR呢，答案是肯定的

首先讲讲为游戏开启RTX HDR的方法，技术评测媒体数毛社的Alex已经做了视频详细阐述了原理、方法以及最终效果，并与windows的自动hdr进行了对比，感兴趣可移步链接https://www.youtube.com/watch?v=BditFs3VR9c，下面直接省流讲解步骤

N网下载NvTrueHDR（链接：https://www.nexusmods.com/site/mods/781?tab=files）

{{< image src="/img/jrqz/post/rtx_hdr/NvTrueHDR.png">}}

打开nvidia控制面板，依次选择管理3D设置->程序设置->添加->想要设置hdr的游戏运行文件（可以先运行一下游戏，一般按照最近使用排序就能看到），之后点击应用（如果没有就不管）

{{< image src="/img/jrqz/post/rtx_hdr/add_game.png">}}

运行第一步下载好的NvTrueHDR.exe，将游戏的执行文件（steam可以右键游戏浏览本地文件）拖入交互窗口，按enter，顺利的话会有VeryHigh / Medium / Low / Disable四个hdr档位可选，输入想要的档位即可，由于rtx hdr会占用gpu性能，我一般选择medium，足以体验hdr带来的视效提升

{{< image src="/img/jrqz/post/rtx_hdr/drag.png">}}

此时系统开启hdr，进入游戏即可享受hdr画面。我随便截了一组开启hdr前后的游戏画面，这里体现不出来hdr带来的亮度变化，但还是明显能看出来亮部细节的提升，实际上在我的hdr600 lgd r8面板显示器上观感提升非常巨大，如果是miniled显示器提升应该会更加明显

开启rtx hdr前：

{{< image src="/img/jrqz/post/rtx_hdr/before.jpg">}}

开启rtx hdr后：

{{< image src="/img/jrqz/post/rtx_hdr/after.jpg">}}

注意有的游戏可能无法正确显示hdr效果，这个似乎和游戏的图形api有关，这点我没有进一步探究

下面介绍让本地的电影、电视剧也享有rtx hdr的一种方法，这里参考[【教程】在Potplayer使用Nvidia RTX HDR](https://www.bilibili.com/video/BV1rx4y1Q7Zc/?vd_source=9280ee2a95fa27db102deae56e90e861)

下载potplayer播放器并安装：https://potplayer.info/download/

使用potplayer打开视频，右键选项->视频，视频渲染器选择内置 Direct3D 11 视频渲染器，勾选10位输出、RTX Video HDR、H/W 处理 D3D11 HDR 输出，点击应用，即可享受hdr视频

{{< image src="/img/jrqz/post/rtx_hdr/potplayersetting.png">}}