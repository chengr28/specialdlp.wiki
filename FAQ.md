### 简体中文

Q：如何查看SDC已经成功被eMule加载？
A：有2个查看方法：
* 查看反吸血选项中显示的DLP版本号是否为SDC的最新版本号，如果不是则说明加载失败；
* 如果SDC对应版本不能起到预期的效果，请浏览下面FAQ所列举的各种情况予以参考解决。

Q：加载失败如何解决？
A：有3种解决方案：
* 请检查文件名（antiLeech.dll.new）是否完全正确；
* 请检查antiLeech.dll.new所放置的位置是否正确，一般放置在原antiLeech.dll的目录内；
* 请检查对应的版本是否正确，x86/x64版本的SDC只能应用在其设计的环境内，版本之间并不通用。

Q：为何SDC的对应版本无法实现其对应的功能？
A：有2种解决方案：
* 请检查自己选择的版本和自己的设想是否相符；
* 请检查是否开启“防封禁”功能，已经开启的请关闭“防封禁限制”功能。

Q：antiLeech.dll.old 是什么文件？能否删除？
A：antiLeech.dll.old 是被替换的DLP，当eMule发现 antiLeech.dll.new 时会自动将 antiLeech.dll 改名为 antiLeech.dll.old ，而同时将 antiLeech.dll.new 改名为 antiLeech.dll 即应用新版本DLP。
注意：如果新版本DLP能被正常加载后，antiLeech.dll.old 即可被删除。

Q：发现了某些不应出现的误伤或漏检怎么办？
A：有2种方案：
* 请首先确认是否应用“失效搭配方案黑名单”中的搭配，应用者请更换eMule客户端或其它系列的DLP；
 * 注意：如果使用以下搭配，将使SDC无法实现其应有正常的功能或者造成漏检，切记不要采用以下的失效搭配（这里提到的均为该 eMule Mod 的最新版本，其它旧版本同样不能保证可以正常工作）：
  * eMule v0.48a eXcalibur 1.85.3 加载所有版本的SDC
    * 后果：无法成功加载DLP
    * 原因：eXcalibur不支持Xtreme官方版DLP
  * eMule v0.49b CN-7 Build 191 Final 加载所有版本的SDC
    * 后果：漏检吸血客户端
    * 原因：CN Mod 对Xtreme官方版DLP支持不佳造成漏检
 * 请联系SDC开发小组寻求解决方法：
  * SDC开发小组的博客： http://blog.sdlpc.net/
  * SDC开发小组的开发邮箱 dev[AT]sdlpc.net 或直接联系核心代码开发人员 chengr28[AT]gmail.com

Q：何谓“屏蔽模式”和“减分模式”？
A：“屏蔽模式”是将对象全部屏蔽的意思，也就是常说的彻底封杀所有吸血骡；“减分模式”是将被定义为SoftBan的对象减少其积分的意思。

Q：如何应用“屏蔽模式”和“减分模式”？
A：应用方法：
* 屏蔽模式：请把反吸血的惩罚方式选项中全部选中“ban”或者“屏蔽”；
* 减分模式：请把反吸血的惩罚方式选项中的“社区客户端”选为“reduce score”或者“减少积分”，其它选项均为“ban”或者“屏蔽”。

Q：使用SDC会不会影响到eMule的下载？
A：使用“屏蔽模式”时可能会有一定的影响，而使用“减分模式”时则完全不会影响eMule的下载。

Q：如果使用“减分模式”是否会错误对某些行为恶劣的吸血客户端进行减分？
A：不会，因为DLP中分为“HardBan”和“SoftBan”的机制。被定义为HardBan的对象，无论反吸血参数如何设置，都会被彻底屏蔽而不会被错误减分
提示：受限于eMule客户端调用DLP的顺序问题，某些本应被彻底屏蔽的客户端可能被错误减少积分，这个问题暂时无法解决。

Q：为何使用SDC的“减分模式”后发现上传队列依然存在大量被减分的客户端？
A：首先需要说明的是，“减分模式”并不同于“屏蔽模式”，仅仅是依照应用DLP的eMule客户端的初始设定来对吸血骡进行减分，并不是完全封禁。

Q：SDC会修补官方DLP的漏检吗？
A：当然会，只要收到官方DLP漏检的报告，SDC小组会尽快升级以修补漏检，同时也会通知Xtreme官方DLP的维护者尽快修复。

Q：哪里能看到SDC完整的更新日志？
A：从43002开始SDC就不再在编译文件(bin)里附带提供更新日志(Changelog)，如果需要浏览更新日志，可以在SDC的源代码(src)里查看，或者移步SDC的项目主页及 SDC Blog。


应用减分模式特别技巧：

* 如果eMule客户端拥有“每个文件一个队列（多队列）”功能，请将其开启；
说明：“每个文件一个队列（多队列）”功能会适当对一些请求稀有文件上传的客户端的进行加分，因为上传队列得分是按比例扣减的，所以上传队列得分越高扣减的幅度也越大。

* 如果eMule客户端支持多积分系统，建议使用“Lovelace”积分系统，然后将所有惩罚吸血骡的选项打开；
说明：选择一个合适的积分系统有利于eMule的文件交换及对吸血客户端的惩罚。
注意：切勿选择使用官方积分系统！
 * 原因：官方积分系统只有奖励机制而没有惩罚机制，故不建议使用。

* 如果eMule客户端拥有“不上传给吸血客户端”(Upload BAN)功能，请将其开启，已开启者请立即将其关闭；
说明：这个功能可以阻止对被减少积分的客户端的上传。
提示：部分eMule客户端的这个功能的含义是将其上传队列得分清零，但这并不能有效阻止对其的上传。

* 如果应用的是“减分模式”同时eMule客户端的减少积分幅度可以调整，请将其调整至最大；
说明：最大限度的减分幅度能有效遏制一些社区加分客户端
提醒：一般可以调整减少积分幅度的eMule客户端中，上传队列得分是按比例扣减的，所以应该将减分幅度调整为×“1”时扣减幅度最大。

* 如果eMule客户端拥有“防封禁限制”功能，切勿将其开启；
说明：“防封禁限制”功能是对“有贡献”的被屏蔽客户端解封的功能，绝不能开启。
后果：可能导致SDC部分甚至全部失效。

* 如果需要转换检测模式（屏蔽模式、减分模式），设置完成后请马上重启eMule；
说明：被屏蔽的客户端有屏蔽时间限制，而从“屏蔽模式”转到“减分模式”时，被屏蔽的客户端不会立刻释放；从“减分模式”转到“屏蔽模式”时，被减分的客户端则不会被重新检测而造成漏检，故设置完成后请马上重启eMule。

***

### 繁體中文

Q：如何查看SDC已經成功被eMule載入？
A：有2個查看方法：
* 查看反吸血選項中顯示的DLP版本號是否為SDC的最新版本號，如果不是則說明載入失敗；
* 如果不能起到SDC對應版本預期的效果，請瀏覽下面FAQ所列舉的各種情況予以參考。

Q：為何SDC的對應版本無法實現其對應的功能？
A：有2種解決方案：
* 請檢查自己選擇的版本和自己的設想是否相符；
* 請檢查是否開啟“防封禁”功能，已經開啟的請關閉“防封禁限制”功能。

Q：載入失敗如何解決？
A：有3種解決方案：
* 請檢查文件名（antiLeech.dll.new）是否完全正確；
* 請檢查antiLeech.dll.new所放置的位置是否正確，一般放置在原antiLeech.dll的目錄內；
* 請檢查對應的版本是否正確，x86/x64版本的SDC只能應用在其設計的環境內，版本之間並不通用。

Q：antiLeech.dll.old是什麼文件？能否刪除？
A：antiLeech.dll.old是被替換的DLP，當eMule發現antiLeech.dll.new時會自動將antiLeech.dll改名為antiLeech.dll.old，而同時會將antiLeech.dll.new改名為antiLeech.dll應用新版本DLP
注意：如果新版本DLP能被正常載入後，antiLeech.dll.old即可被刪除。

Q：發現了某些不應出現的誤傷或漏檢怎麼辦？
A：有2種方案：
* 請首先確認是否應用“失效搭配方案黑名單”中的搭配，應用者請更換eMule用戶端或其它系列的DLP；
 * 注意：如果使用以下搭配，將使SDC無法實現其應有正常的功能或者造成漏檢，切記不要採用以下的失效搭配：
  * eMule v0.48a eXcalibur 1.85.3 加載所有版本的SDC
    * 後果：無法成功加載DLP
    * 原因：eXcalibur不支持Xtreme官方版DLP
  * eMule 0.49b CN-7 Build 191 Final 加載所有版本的SDC
    * 後果：漏檢吸血用戶端
    * 原因：CN Mod對Xtreme官方版DLP支持不佳造成漏檢
 * 請聯繫SDC開發小組尋求解決方法：
  * SDC開發小組的Blog： http://sdlpc.net/
  * SDC開發小組的開放郵箱dev[AT]sdlpc.net 或直接聯繫核心代碼開發人員chengr28[AT]gmail.com

Q：何謂“屏蔽模式”和“減分模式”？
A：“屏蔽模式”是將對象全部忽略的意思，也就是常說的徹底封殺所有吸血騾；“減分模式”是將被定義為SoftBan的對象減少其積分的意思。

Q：如何應用“屏蔽模式”和“減分模式”？
A：應用方法：
* 屏蔽模式：請把反吸血的懲罰方式選項中全部選中“ban”或者“屏蔽”；
* 減分模式：請把反吸血的懲罰方式選項中的“社區用戶端”選為“reduce score”或者“減少積分”，其它選項均為“ban”或者“屏蔽”。

Q：使用SDC會不會影響到eMule的下載？
A：使用“屏蔽模式”時可能會有一定的影響，而使用“減分模式”時則完全不會影響eMule的下載。

Q：如果使用“減分模式”是否會錯誤對某些行為惡劣的吸血用戶端進行減分？
A：不會，因為DLP中分為“HardBan”和“SoftBan”的機制。被定義為HardBan的對象，無論反吸血參數如何設置，都會被徹底屏蔽而不會被錯誤減分
注意：受限於eMule用戶端調用DLP的順序問題，某些本應該被徹底屏蔽的用戶端可能會被錯誤減少積分，這個問題暫時無法解決。

Q：為何使用SDC的“減分模式”後發現上傳隊列依然存在大量被減分的用戶端？
A：首先需要說明的是，“減分模式”並不同於“屏蔽模式”，僅僅是依照應用DLP的eMule用戶端的初始設定來對吸血騾進行減分，並不是完全封禁。

Q：SDC會修補官方DLP的漏檢嗎？
A：當然會，只要收到官方DLP漏檢的報告，SDC小組會盡快升級以修補漏檢，同時也會通知Xtreme官方DLP的維護者盡快修復。

Q：哪裡能看到SDC完整的更新日誌？
A：從43002開始SDC就不再在編譯文件(bin)裡附帶提供更新日誌(ChangeLog)，如果需要瀏覽更新日誌，可以在SDC的源代碼(src)裡查看，或者移步SDC的項目主頁或者Blog。


應用減分模式特別技巧：

* 如果eMule用戶端擁有“每個文件一個隊列（多隊列）”功能，請將其開啟；
說明：“每個文件一個隊列（多隊列）”功能會適當對一些請求稀有文件上傳的用戶端的進行加分，而因  為上傳隊列得分是按比例扣減的，所以上傳隊列得分越高扣減的幅度也越大。

* 如果eMule用戶端支持多積分系統，建議使用“Lovelace”積分系統，然後將所有懲罰吸血騾的選項打開；
說明：選擇一個合適的積分系統有利於eMule的文件交換。
注意：選擇積分系統時切勿選擇官方積分系統！
 * 原因：官方積分系統只有獎勵機製而沒有懲罰機制，故不建議使用！

* 如果eMule用戶端擁有“不上傳給吸血用戶端”(Upload BAN)功能，請將其開啟；
說明：這個功能可以阻止對被減少積分的用戶端的上傳。
注意：部分eMule用戶端的這個功能是將上傳隊列得分置零，這並不能有效阻止對其的上傳！

* 如果應用的是“減分模式”同時eMule用戶端的減少積分幅度可以調整，請將其調整至最大；
說明：最大限度的減分幅度能有效遏制一些社區加分用戶端
提醒：一般可以調整減少積分幅度的eMule用戶端中，上傳隊列得分是按比例扣減的，所以應該將減分幅度調整為×“1”時扣減幅度最大。

* 如果eMule用戶端擁有“防封禁限制”功能，切勿將其開啟；
說明：“防封禁限制”功能是對“有貢  獻”的被屏蔽用戶端解封的功能，絕不能開啟。
後果：加載SDC基本上形同虛設

* 如果eMule用戶端轉換檢測模式（屏蔽模式、減分模式）設置完成後請馬上重啟eMule；
說明：被屏蔽的用戶端有屏蔽時間限制，而從“屏蔽模式”轉到“減分模式”時，被屏蔽的用戶端不會立刻釋放；從“減分模式”轉到“屏蔽模式”時，被減分的用戶端則不會被重新檢測而造成漏檢。所以設置完成後請馬上重啟eMule。


***

### English

Q: How do I know the SDC is loaded successfully.
A:
* Check the AntiLeech version in eMule - Options - Xtreme II/AntiLeech.
* If no match results is found, please continue to read this FAQ.

Q: What can I do if the SDC loading failed.
A:
* Please check the file name of antiLeech.dll.
* Please check the antiLeech.dll folder.
* Please check the version about platform of system&eMule(x86/x64).

Q: Could not find the result which you need.
A:
* Please check the SDC version whether you need.
* Please turn Anti-Banned off or set "0".

Q: What is antiLeech.dll.old?
A: It is old version of DLP, you can delete it anytime.

Q: What can you do when you has found lost checks?
A: 
* Please check the black list:
 * You will find this problem if you use those combinations between eMule and DLP version.
  * eMule v0.48a eXcalibur 1.85.3
    * eMule eXcalibur is not suppost Xtreme official DLP.
  * eMule v0.49b CN-7 Build 191 Final
    * eMule CN Mod is not suppost all the Xtreme official DLP check.
 * Please make contact with us:
  * SDC Blog: http://blog.sdlpc.net/
  * Report to exploitation mail dev[AT]sdlpc.net or SDC Project owner's email: chengr28[AT]gmail.com

Q: What is the Ban mode or Reduce Score mode?
A: Ban mode means ban all clients that SDC find it is a leecher.
　Reduce Score mode means reduce the SoftBan leechers, but also it can ban all HardBan leechers.

Q: How to use the Ban mode or Reduce Score mode?
A: 
* Ban mode: eMule - Options - AntiLeech - All set "ban"
* Reduce Score mode: eMule - Options - AntiLeech - Community set "reduce score" and other set "ban"

Q: Will the download speed drop after using SDC?
A: Sometimes using Ban mode will drop the download speed, but Reduce Score mode never has this problem.

Q: Will the very bad leechers be passed or be reduced score when using Reduce Score mode?
A: No, because of the eMule rules between HardBan and SoftBan.
 * Sometimes it will appear, because of the eMule antiLeech sequence check. It cannot be solved now.

Q: Why leechers appear in upload queue?
A: The Reduce Score mode is different from Ban mode. It does NOT ban all leechers﻿.

Q: Will SDC fix the Xtreme official DLP?
A: Of course, also we will report problems to Xtreme Project Develop Team.

Q: Where can you see the Changelog?
A: It is in source archive, SDC Project website and SDC Blog.

### Some advice for using Reduce Score mode:

* Please turn "One File One Queue" on.
 * The way to reducing score is a proportion method, and this option is useful to remove leechers from queue.
 
* Please set the credit system to "Lovelace", and turn all the punishing rules on.
 Warning: Do NOT set the credit system to eMule official credit system, because there are not any punishing rules in it!

* Please turn "Upload BAN" on.
 * It can refuse the SoftBan leechers downing from us, but not refuse their uploading.

* Please change the reducing score proportion to maximum.
 * It can remove the SoftBan leecher from upload queue effectively.

* Please turn "Anti-Banned" OFF or set "0".
 * It will remove some leecher from banned list including HardBan!

* Please reboot the eMule if you change the mode.
 Notice: AntiLeech is not banning someone all the time. If you change from Ban mode to Reduce Score mode, leechers which passed the check before will NOT be removed after the change of mode. If you changed from Reduce Score Mode to Ban Mode, leechers which in upload queue could not be rechecked.