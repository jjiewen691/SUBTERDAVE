# SUBTERDAVE

**Baldi 追逐戰同人改造包** — 把《SUBTERBALDIX》(SUBTERCULL2) 裡那隻綠衣角色，整套換成自繪的 Dave 二創立繪，並同步改掉應用的對外名稱。

改法不是套模組，而是**直接改寫 Unity IL2CPP 的序列化貼圖資源**：從原本的 APK 抽出 `assets/bin/Data/data.unity3d`，用 UnityPy 逐張重寫 `Texture2D`（ETC2_RGBA8、單層 mipmap），再重新打包、對齊、簽名。整套流程沒有 Unity 編輯器參與，所以沒有動到任何遊戲邏輯。

## 三個形態

| 形態 | 觸發時機 | 對應貼圖 | 使用的立繪 |
|---|---|---|---|
| 一階段 | 追逐全程、站立待機 | `Walk - <角度>-<禎>`（16 方位 × 11 禎）、`Idle`、`Baldi_Slap*` | 16 方位正面立繪 |
| 二階段 | 觸發 Boss 戰 | `SUB_Dash`、`alert*`、`HeadLoad*`、`Bald_Frown*` | 火焰墨鏡叼菸立繪 |
| 三階段 | 冒險模式碰到出口 | `form`、`BEL_Angry*` | 折疊斜置立繪 |

共替換 **327 張**貼圖。跳繩女角色（`JumpRope_*`）與 UI 圖示維持原樣。

![360 度全方向預覽](preview/立繪預覽_v6_全方向.jpg)

![狀態貼圖預覽](preview/狀態貼圖.jpg)

## 尺寸處理

等比縮放、不裁切，腳底對齊原圖 bbox 底邊、水平置中原 bbox 中心；各方位統一目標高度，避免轉向時角色忽大忽小。

## 下載

到 [Releases](../../releases/latest) 下載 `SUBTERDAVE_v10.apk`。

- 包名：`com.BasicallyGames.SUBTERCULL6`（與前幾版 SUBTERBALDI6 相同，可直接覆蓋升級）
- 桌面名稱：`SUBTERDAVE`
- 遊戲內標題與 Mod 選單標題同步改名為 `SUBTERDAVE`
- 簽名：自建 key（CN=SubterBaldi），與原版 `SUBTERBALDIX` 的 key 不同，所以**不能**直接覆蓋原版安裝，需先卸載原版或與它共存
- 大小：73 MB（bundle 25 MB，`data.unity3d` 保持不壓縮存放）

## 已知問題

冒險模式碰到出口後、通關流程跑到一半時按暫停，會讓怪物消失且門保持鎖住，恢復後走不出去。這是原版程式邏輯（IL2CPP，無編輯器環境無法改機器碼），不是貼圖層問題。暫時做法：到出口那刻別按暫停。

## 技術備註

打包時 `assets/bin/Data/data.unity3d` 必須以 STORED（不壓縮）方式放進 APK，且不可對 LZ4 壓縮過的 bundle 做位元組級字串替換——兩者任一發生都會導致啟動時報 `Unable to initialize the Unity Engine`。改字串要在 UnityPy 內以物件層（`set_raw_data`）改寫後重新封裝。

- 目標版本：`SUBTERBALDIX` v5（versionCode 1、targetSdk 35、arm64-v8a + armeabi-v7a）
- 工具鏈：UnityPy 1.25.4、Pillow、apktool、zipalign、apksigner（build-tools 34.0.0）
- 原版貼圖格式：RGBA32、mip=1；改寫後統一 ETC2_RGBA8 以控制體積

> 本專案為個人二次創作改造，僅供學習與同人交流，不含原版遊戲本體。原作版權歸 Basically Games 所有。
