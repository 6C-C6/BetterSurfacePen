# BetterSurfacePen
optimize surface pen to have better OSU experience  
By 6C-C6  

[[English]](#English)  [[中文]](#中文)  

---

### English

This is a patch for the driver of Microsoft Surface's digital pen, **TouchPenProcessorXXXX.dll**.  

It will skip the smoothing step of the pen, and thus may reduce the latency by 3 or 4 report frame, which is 50+ms.  

*All the tests were done on one Surface Pro 7+, with the unpatched driver name __TouchPenProcessor0C1A.dll__, may not work on other models*.  

Comparation in OSU!, with 59Hz screen and 472Hz framerate.  
![Result Video](https://github.com/user-attachments/assets/1d4f24d0-8729-497b-8270-f1c8c265fdbd)  




version v2 may have no difference from v1, but v2 has been tested for tens of hours.  

Steps to install/remove the patch:  
**Be sure you have a keyboard or a mouse, and have basic understandings about computer and Windows!**.  

1. Disable secure boot in BIOS (may not required, but I keept it off)  
2. Run ```bcdedit /set testsigning on``` in CMD or PowerShell as administrator  
3. Restart  
4. Uninstall old driver  
  a.1. Run ```Get-WindowsDriver -Online | where OriginalFileName -match "touchpen"``` in PowerShell as administrator  
  a.2. **OriginalFileName** should be **surfacetouchpenprocessorupdate.inf**, while **Driver** is **oemXX.inf**  
  a.3. Run ```pnp-util /delete-driver oemXX.inf /uninstall``` in CMD or PowerShell as administrator  
  b. You can also use 3rd-party tools like Dirver Store Explorer  
5. Run ```pnp-util /add-driver XXX/patched_vXX/SurfaceTouchPenProcessorUpdate.inf /install``` in CMD or PowerShell as administrator  
\*It will show that the Signature is invalid. That's because I use the original catalog file on patched version, and that's also why some 3rd-party tools can't install it. If you worry about virus, you can run ```comp TouchPenProcessorXXXX.dll TouchPenProcessorYYYY.dll``` and varify that only a few differences between patched and original version.  
6. Run ```bcdedit /set testsigning off```  
7. Restart, and enable secure safe boot.  
If you're installing the unpatched one, you can skip step 2、3、6, or just use 3rd-party tools.  

---

### 中文

这是个Surface平板触控笔驱动的补丁，驱动名是**TouchPenProcessorXXXX.dll**.  

它的作用机制是直接跳过该驱动里的笔迹平滑算法，这会减小3或者4个报表帧（懒得分析到底是多少了，但看起来平均每秒有60个报表帧），从而减小50ms以上的响应延迟。  

*我只在我的 Surface Pro 7+ 上做过测试，原始驱动是 __TouchPenProcessor0C1A.dll__，在其它型号的平板上可能不生效*。  

打OSU用的，补丁之后体感延迟明显减小了。屏幕是59Hz的，刷新率472Hz  
![效果演示](https://github.com/user-attachments/assets/1d4f24d0-8729-497b-8270-f1c8c265fdbd)

补丁版本v1和v2实际效果应该没有区别，但我装v2打了几十小时，没有稳定性问题。  

如何安装/卸载该补丁：  
**在做以下事情前，请确保你有键盘或鼠标，以免触控失效的赛博灯泡。同时，你需要对电脑和Windows有基础的认知，这些认知不应来自生成式AI等不可信来源。**  
1. 在BIOS中关闭secure boot安全启动（这可能是不需要的，但我在调试的时候一直没把它开回来）
2. 在CMD或PowerShell里以管理员身份运行```bcdedit /set testsigning on```  
3. 重启电脑  
4. 卸载老驱动  
  a.1. 在PowerShell里以管理员身份运行```Get-WindowsDriver -Online | where OriginalFileName -match "touchpen"```找到目标驱动  
  a.2. 目标驱动的 **OriginalFileName** 项应当是 **surfacetouchpenprocessorupdate.inf**，同时其 **Driver** 项是 **oemXX.inf**  
  a.3. 在CMD或PowerShell里以管理员身份运行```pnp-util /delete-driver oemXX.inf /uninstall```以完全卸载该驱动  
  b. 你也可以用Dirver Store Explorer之类的第三方工具来卸载驱动  
5. 在CMD或PowerShell里以管理员身份运行```pnp-util /add-driver XXX/patched_vXX/SurfaceTouchPenProcessorUpdate.inf /install```，其中“XXX/patched_vXX/”是补丁所在的文件夹  
\*运行指令后会弹出签名无效的警告。这是正常的，因为我直接把原驱动的签名复制过来了。这也是为什么一些第三方软件无法安装这个带补丁的驱动。如果你担心它可能包含病毒，你可以运行```comp TouchPenProcessorXXXX.dll TouchPenProcessorYYYY.dll```来对比有无补丁的驱动，它们只有几个字节的差异，这足以证明补丁不包含病毒。（如果你仍认为它可能是恶意程序，那就别用）  
6. 运行```bcdedit /set testsigning on```（这个没开启的话OSU不能登账号传成绩）  
7. 重启，开启secure boot安全启动。  
如果你在安装不带补丁的原驱动，你可以跳过步骤2、3、6，或者直接用第三方工具。  

我不知道官方会不会有版权炮之类的，但管它的，我直接把原驱动塞releases里得了。  
