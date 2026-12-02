---
title: 建立並設定 Windows 11 虛擬機
sidebar_position: 50
mdx:
  format: md
---

# 建立並設定 Windows 11 虛擬機

說明如何在 Arcfra AOC 佈建 Windows 11 虛擬機、管理 ISO 映像檔,並掛載 VM Tools 完成初始設定。共 84 個步驟,每步附操作截圖。

## 進入 AOC 並建立虛擬機

**步驟 1**:開啟瀏覽器,前往 AOC 管理介面(https://AOC_IP)

![步驟 1](/img/arcfra/win11-vm/step-01.png)

**步驟 2**:點擊「Create」

![步驟 2](/img/arcfra/win11-vm/step-02.png)

**步驟 3**:點擊「Create new VM」

![步驟 3](/img/arcfra/win11-vm/step-03.png)

## 設定虛擬機規格並建立

**步驟 4**:點擊「Datastore」下拉欄位

![步驟 4](/img/arcfra/win11-vm/step-04.png)

**步驟 5**:選擇資料存放區「ComputeNodesDatastore」(iSCSI)

![步驟 5](/img/arcfra/win11-vm/step-05.png)

**步驟 6**:點擊「VM name」欄位

![步驟 6](/img/arcfra/win11-vm/step-06.png)

**步驟 7**:輸入虛擬機名稱「Win11-Test」

**步驟 8**:點擊「Guest OS type」欄位

![步驟 8](/img/arcfra/win11-vm/step-08.png)

**步驟 9**:選擇「Windows」

![步驟 9](/img/arcfra/win11-vm/step-09.png)

**步驟 10**:點擊「Next」

![步驟 10](/img/arcfra/win11-vm/step-10.png)

**步驟 11**:點擊 vCPU 欄位

![步驟 11](/img/arcfra/win11-vm/step-11.png)

**步驟 12**:輸入 vCPU 數量「4」

**步驟 13**:選擇記憶體「8 GiB」

![步驟 13](/img/arcfra/win11-vm/step-13.png)

**步驟 14**:點擊「Next」

![步驟 14](/img/arcfra/win11-vm/step-14.png)

**步驟 15**:點擊磁碟「Capacity」欄位

![步驟 15](/img/arcfra/win11-vm/step-15.png)

**步驟 16**:輸入磁碟容量「100」(GiB)

**步驟 17**:點擊 CD-ROM 的「Load the ISO image」

![步驟 17](/img/arcfra/win11-vm/step-17.png)

**步驟 18**:展開 ISO 清單(目前顯示 aoc-v4.10.0.el9.x86_64.iso)

![步驟 18](/img/arcfra/win11-vm/step-18.png)

**步驟 19**:選擇「Wins11_ZH-TW_DV9.iso」

![步驟 19](/img/arcfra/win11-vm/step-19.png)

**步驟 20**:系統提示:此 ISO 不在所選的資料存放區,建立虛擬機時會先將 ISO 分發過去(可能需要一段時間)

![步驟 20](/img/arcfra/win11-vm/step-20.png)

**步驟 21**:確認右側規格摘要(叢集、主機、資料存放區、名稱等)

![步驟 21](/img/arcfra/win11-vm/step-21.png)

**步驟 22**:點擊「Next」

![步驟 22](/img/arcfra/win11-vm/step-22.png)

**步驟 23**:網路裝置:VM network 選擇「(Access) default」

![步驟 23](/img/arcfra/win11-vm/step-23.png)

**步驟 24**:選擇虛擬交換器「vs0」

![步驟 24](/img/arcfra/win11-vm/step-24.png)

**步驟 25**:點擊「Next」

![步驟 25](/img/arcfra/win11-vm/step-25.png)

**步驟 26**:其他設定:開啟 Firmware 下拉選單(預設為 BIOS)

![步驟 26](/img/arcfra/win11-vm/step-26.png)

**步驟 27**:選擇「UEFI」

![步驟 27](/img/arcfra/win11-vm/step-27.png)

**步驟 28**:點擊「Create VM」

![步驟 28](/img/arcfra/win11-vm/step-28.png)

## 分發 ISO 並啟動虛擬機

**步驟 29**:點擊右上角的工作(Task)圖示

![步驟 29](/img/arcfra/win11-vm/step-29.png)

**步驟 30**:確認工作清單:正在分發 ISO 映像檔「Wins11_ZH-TW_DV9.iso」

![步驟 30](/img/arcfra/win11-vm/step-30.png)

**步驟 31**:建立完成後,切換到「VM」分頁

![步驟 31](/img/arcfra/win11-vm/step-31.png)

**步驟 32**:點擊虛擬機「Win11-Test」

![步驟 32](/img/arcfra/win11-vm/step-32.png)

**步驟 33**:點擊「Start」

![步驟 33](/img/arcfra/win11-vm/step-33.png)

**步驟 34**:在確認視窗再按一次「Start」

![步驟 34](/img/arcfra/win11-vm/step-34.png)

## 開始安裝 Windows 11

**步驟 35**:點擊「Terminal」開啟主控台

![步驟 35](/img/arcfra/win11-vm/step-35.png)

**步驟 36**:點擊右上角「Shortcuts」

![步驟 36](/img/arcfra/win11-vm/step-36.png)

**步驟 37**:在畫面出現 Press any key to boot from CD or DVD 時點擊視窗

![步驟 37](/img/arcfra/win11-vm/step-37.png)

**步驟 38**:輸入任意按鍵(範例輸入「rrr」)以從光碟開機

**步驟 39**:Windows 安裝程式:選擇語言與格式後點擊「下一步」

![步驟 39](/img/arcfra/win11-vm/step-39.png)

**步驟 40**:點擊「下一步」

![步驟 40](/img/arcfra/win11-vm/step-40.png)

**步驟 41**:選擇「安裝 Windows 11」並勾選同意事項

![步驟 41](/img/arcfra/win11-vm/step-41.png)

**步驟 42**:點擊「下一步」

![步驟 42](/img/arcfra/win11-vm/step-42.png)

**步驟 43**:產品金鑰頁面:點擊「我沒有產品金鑰」

![步驟 43](/img/arcfra/win11-vm/step-43.png)

**步驟 44**:選擇要安裝的版本

![步驟 44](/img/arcfra/win11-vm/step-44.png)

**步驟 45**:選擇版本(範例為 Windows 11 專業版)後點擊「下一步」

![步驟 45](/img/arcfra/win11-vm/step-45.png)

**步驟 46**:接受授權條款

![步驟 46](/img/arcfra/win11-vm/step-46.png)

## 掛載 ARCFRA VM Tools ISO

**步驟 47**:安裝中途需要載入驅動:回到 Arcfra 管理介面,點擊虛擬機的「Edit」

![步驟 47](/img/arcfra/win11-vm/step-47.png)

**步驟 48**:點擊「Edit disk」

![步驟 48](/img/arcfra/win11-vm/step-48.png)

**步驟 49**:點擊 CD-ROM(#2 Wins11_ZH-TW_DV9.iso)

![步驟 49](/img/arcfra/win11-vm/step-49.png)

**步驟 50**:展開 ISO image 下拉選單

![步驟 50](/img/arcfra/win11-vm/step-50.png)

**步驟 51**:選擇「ARCFRA_VMTOOLS-4.2.0-2604170706.iso」

![步驟 51](/img/arcfra/win11-vm/step-51.png)

**步驟 52**:點擊「Save」

![步驟 52](/img/arcfra/win11-vm/step-52.png)

## 載入 VirtIO 儲存驅動程式

**步驟 53**:切回「Terminal - Win11-Test」分頁

**步驟 54**:安裝程式找不到硬碟:點擊「載入驅動程式」

![步驟 54](/img/arcfra/win11-vm/step-54.png)

**步驟 55**:點擊「瀏覽」

![步驟 55](/img/arcfra/win11-vm/step-55.png)

**步驟 56**:展開光碟機 D:(ARCFRA_VMTOOLS)

![步驟 56](/img/arcfra/win11-vm/step-56.png)

**步驟 57**:展開「driver」資料夾

![步驟 57](/img/arcfra/win11-vm/step-57.png)

**步驟 58**:選擇對應版本資料夾(例如 266)

![步驟 58](/img/arcfra/win11-vm/step-58.png)

**步驟 59**:展開「viosci」(vioscsi)

![步驟 59](/img/arcfra/win11-vm/step-59.png)

**步驟 60**:展開 vioscsi 底下的作業系統資料夾

![步驟 60](/img/arcfra/win11-vm/step-60.png)

**步驟 61**:選擇「w11」

![步驟 61](/img/arcfra/win11-vm/step-61.png)

**步驟 62**:展開「w11」,選擇「amd64」

![步驟 62](/img/arcfra/win11-vm/step-62.png)

**步驟 63**:點擊「確定」

![步驟 63](/img/arcfra/win11-vm/step-63.png)

**步驟 64**:確認驅動程式清單出現「Red Hat VirtIO SCSI pass-through controller」

![步驟 64](/img/arcfra/win11-vm/step-64.png)

**步驟 65**:點擊「下一步」安裝驅動程式

![步驟 65](/img/arcfra/win11-vm/step-65.png)

## 換回 Windows ISO 並繼續安裝

**步驟 66**:驅動載入後硬碟出現。再次回到 Arcfra 管理介面,點擊「Edit」

![步驟 66](/img/arcfra/win11-vm/step-66.png)

**步驟 67**:點擊「Edit disk」

![步驟 67](/img/arcfra/win11-vm/step-67.png)

**步驟 68**:點擊 CD-ROM(#2 ARCFRA_VMTOOLS-4.2.0-26....iso)

![步驟 68](/img/arcfra/win11-vm/step-68.png)

**步驟 69**:展開 ISO image 下拉選單

![步驟 69](/img/arcfra/win11-vm/step-69.png)

**步驟 70**:換回「Wins11_ZH-TW_DV9.iso」

![步驟 70](/img/arcfra/win11-vm/step-70.png)

**步驟 71**:點擊「Save」

![步驟 71](/img/arcfra/win11-vm/step-71.png)

**步驟 72**:切回「Terminal - Win11-Test」分頁

**步驟 73**:選擇未配置的空間後點擊「下一步」

![步驟 73](/img/arcfra/win11-vm/step-73.png)

## 完成安裝與初始設定

**步驟 74**:確認安裝摘要後點擊「安裝」

![步驟 74](/img/arcfra/win11-vm/step-74.png)

**步驟 75**:安裝完成重新開機後,進入 OOBE 設定:選擇地區「台灣」

![步驟 75](/img/arcfra/win11-vm/step-75.png)

**步驟 76**:選擇鍵盤配置(範例為「微軟注音」)

![步驟 76](/img/arcfra/win11-vm/step-76.png)

**步驟 77**:(等待系統處理中,約需數分鐘)

## 掛載 VM Tools 並安裝

**步驟 78**:進入 Windows 後,回到 Arcfra 管理介面,在 Disk 區塊點擊「Edit」

![步驟 78](/img/arcfra/win11-vm/step-78.png)

**步驟 79**:點擊 CD-ROM(Wins11_ZH-TW_DV9.iso)

![步驟 79](/img/arcfra/win11-vm/step-79.png)

**步驟 80**:改掛載 ARCFRA_VMTOOLS ISO 並點擊「Save」

![步驟 80](/img/arcfra/win11-vm/step-80.png)

**步驟 81**:切回「Terminal - Win11-Test」分頁

**步驟 82**:Windows 偵測到光碟機 D:(ARCFRA_VMTOOLS),點擊自動播放提示

![步驟 82](/img/arcfra/win11-vm/step-82.png)

**步驟 83**:選擇「執行 ARCFRA_VM_TOOLS_INSTALL.exe」

![步驟 83](/img/arcfra/win11-vm/step-83.png)

**步驟 84**:使用者帳戶控制提示:點擊「是」,開始安裝 VM Tools

![步驟 84](/img/arcfra/win11-vm/step-84.png)
