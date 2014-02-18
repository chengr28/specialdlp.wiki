## 简体中文

### SDC与官方DLP之间的主要差别：
所有SDC均是基于Xtreme官方DLP的严格版本。
在Xtreme官方DLP的基础上，SDC将VeryCD-Mod和VeryCD-EasyMule-Mod（第1版）中的部分或全部加入了SoftBan列表，原因是GPL-Breaker、私有网络和社区客户端等不良行为。


### 加载方法：
1.将eMule关闭，把解压出来的antiLeech.dll.new文件放到原来antiLeech.dll所在的目录，并重新启动eMule（强烈建议使用这种加载方法，因为这种方法可以把全部新版的检测加载到eMule中，第2种方法重新加载后已经连接成功的客户端不会被重新检测，且新版本的所有检测不一定都能使用。）
2.或者直接把解压出来的antiLeech.dll.new文件放到原来antiLeech.dll所在的目录，然后在反吸血选项（Xtreme II）中单击“Reload”


### 关于配置文件真实读取目录问题：
此设置可以在安装eMule的过程中进行选择，不过也可以在以后任何时候在『选项->扩展设置』里进行设置。请注意这个问题，否则可能会造成SDC未被正确加载。

1.在程序目录下保存配置和下载：程序目录下的Config文件夹内
2.每个用户的配置和下载是独立的：
 * Vista/7/8以及更新版本：%userprofile%\AppData\Local\eMule\config 也就是 System:\Users\[您的用户名]\AppData\Local\eMule\config
 * XP/2000等旧版本：%userprofile%\Application Data\eMule\config 也就是 System:\Documents and Settings\[您的用户名]\Application Data\eMule\config
3.所有的用户共用相同的配置和下载（仅限Vista/7/8以及更新版本）：%AllUsersProfile%\eMule\Config 也就是 System:\ProgramData\eMule\Config

### SDC版本介绍：

* bin：已编译的二进制程序，可直接在计算机上使用
* src：SDC的C++源代码
提醒1：SDC基于 Microsoft Visual C++ 2012 制作
提醒2：使用SDC的源代码前请认真阅读以下使用许可协议：
       * Source-License：eMule以及Xtreme DLP的使用许可
       * GNU-GPL-v2.0：GNU通用公共许可证v2的部分副本

* x86：用于32位（x86）计算机的SDC版本
提醒：多数家用计算机及使用的eMule程序均为32位，因此您一般应该使用x86版本而不是x64版本
* x64：用于64位（x64）计算机的SDC版本
提醒：适用于64位计算机及x64编译的eMule版本，x64的SDC版本只能用于64位计算机上
注意：SDC的x64版本是专门为原生x64的eMule程序编译的，因为现阶段绝大多数eMule程序的编译目标平台为x86，所以您应该使用x86版本的SDC而非x64版本的SDC！


* Lite：Xtreme官方DLP修补漏检版本。
* All-VeryCD-Mod：对所有VeryCD系列客户端进行检测的版本，其中所有 VeryCD Mod 和easyMule被加入了软性吸血列表。
* VeryCD-EasyMule-Mod：EasyMule被加入了软性吸血列表。
* VeryCD-Default-NickNames：所有昵称中含有VeryCD客户端默认昵称的 VeryCD Mod 和easyMule加入到软性吸血列表。

***

## 繁体中文

### SDC與官方DLP之間的主要差別：
所有SDC均是基於Xtreme官方DLP的嚴格版本。
在Xtreme官方DLP的基礎上，SDC將VeryCD-Mod和VeryCD-EasyMule-Mod（第1版）中的部分或全部加入了SoftBan列表，原因是GPL-Breaker、私有網路和社區客戶端等不良行為。


### 擴充安裝方法：
1.將eMule關閉，把解壓出來的antiLeech.dll.new文件放到原來antiLeech.dll所在的目錄，並重新啟動eMule（強烈建議使用這種擴充安裝方法，因為這種方法可以把全部新版的檢測載入到eMule中，第2種方法重新載入後已經連接成功的用戶端不會被重新檢測，且新版本的所有檢測不一定都能使用。）
2.或者直接把解壓出來的antiLeech.dll.new文件放到原來antiLeech.dll所在的目錄，然後在反吸血選項（Xtreme II）中滑鼠左鍵點選「Reload」一次


### 關於設定文件讀取真實目錄問題：
此設定可以在安裝eMule的過程中進行選擇，不過也可以在以後任何時候在「選項->擴充設定」裡進行設定。請注意這個問題，否則可能會造成SDC未被正確載入。

1.在程式目錄下保存設定和下載：程式目錄下的Config文件夾內
2.每個使用者的設定和下載是獨立的：
 * Vista/7/8以及更新版本：%userprofile%\AppData\Local\eMule\config 亦即 System:\Users\[您的用戶名]\AppData\Local\eMule\config
 * XP/2000等舊版本：%userprofile%\Application Data\eMule\config 亦即 System:\Documents and Settings\[您的用戶名]\Application Data\eMule\config
3.所有的使用者共用相同的設定和下載（僅限Vista/7/8以及更新版本）：%AllUsersProfile%\eMule\Config 亦即 System:\ProgramData\eMule\Config

### SDC版本介紹：

* bin：已經編輯好的二進製程式，可以直接在電腦上使用
* src：SDC的C++啟動原始碼
提醒1：SDC基於Microsoft Visual C++ 2012 製作
提醒2：使用SDC的啟動原始碼前請認真閱讀以下使用許可協議：
       * Source-License：eMule以及Xtreme DLP的使用許可
       * GNU-GPL-v2.0：GNU通用公共許可證v2的部分副本

* x86：用於32位（x86）電腦系統的SDC版本
提醒：大多數家用電腦均為32位元，因此您應該一般使用x86版本而不是x64版本
* x64：用於64位（x64）電腦系統的SDC版本
提醒：x64的SDC版本只能用於64位元電腦系統上
注意：SDC的x64版本是專門為原生x64的eMule程式編寫，因為現階段絕大多數eMule程序的編譯目標平台為x86，所以您應該使用x86版本的SDC而非x64版本的SDC！

* Lite：Xtreme官方DLP修補漏檢版本。
* All-VeryCD-Mod：對所有VeryCD系列用戶端進行檢測的版本，其中所有 VeryCD Mod 和EasyMule被加入了軟性吸血列表。
* VeryCD-EasyMule-Mod：EasyMule被加入了軟性吸血列表。
* VeryCD-Default-NickNames：所有暱稱中含有VeryCD用戶端默認暱稱的 VeryCD Mod 和EasyMule加入到軟性吸血列表。

***

## English

### Difference from Xtreme official DLP version:
All SDC version are based on Xtreme official DLP version.
VeryCD-Mod and VeryCD-EasyMule-Mod(1.0) adds to SoftBan list in SDC, because of GPL-Breaker, private network and community client.

### Usage﻿:
1.Close the eMule, then extract "antiLeech.dll.new" from the compressed file and move it to the directory where the original "antiLeech.dll" is. Then restart eMule. (This method is highly recommanded since all the latest check would be loaded with emule. On the contrary, the second method won't assure you that the latest check would be in use.)
2.Or extract the 7z archive and take the antiLeech.dll.new which you need into the folder that there is an antiLeech.dll. Then go to eMule - Options - AntiLeech and click "reload".

### About the true config folder of eMule
You can select the modes which decide the config folder in eMule. The option is in eMule - Options - Extended.
1."Each user has its own configuration and downloads", the folder is in:
 * Windows Vista/7/8 or other new version: %userprofile%\AppData\Local\eMule\config (System:\Users\[UserName]\AppData\Local\eMule\config)
 * Windows 2000/XP or the other old one: %userprofile%\Application Data\eMule\config (System:\Documents and Settings\[UserName]\Application Data\eMule\config)
2."Everyone has the same configuration and downloads" (Only Windows Vista/7/8 or other new version), the folder is in %AllUsersProfile%\eMule\config (System:\ProgramData\eMule\config)
3."Store config and downloads in the program directory", the folder is in the program folder.

### SDC versions:

* bin：Binary, it can be used in Windows.
* src：C++ source.
 * It is based on Microsoft Visual C++ 2012.
 * Also if you want to use those codes, pay attention to their licenses:
       * eMule Xtreme Mod&Xtreme DLP License(Source-License.txt)
       * GNU GPL v2.0 License(GNU-GPL-v2.0.txt)

* x86：It is the 32-bit Windows&eMule version.
 * Most of computer and eMule version are 32-bit now, so you should use this version.
* x64：It is the 64-bit Windows&eMule version.
 * It could be only used for 64-Bit Windows&eMule, not in 32-Bit Windows%eMule version.
 * Pay attention of the SDC x64 version, it can be only run in x64 eMule program which targeted platform is x64.

* Lite：It fixed the Xtreme official DLP.
* All-VeryCD-Mod：It can check all VeryCD-Mod and VeryCD-EasyMule-Mod.
* VeryCD-EasyMule-Mod：It can check all VeryCD-EasyMule-Mod without old VeryCD-Mod version.
* VeryCD-Default-NickNames：It can check all VeryCD-Mod and VeryCD-EasyMule-Mod whose nickname is in the black dafault list.