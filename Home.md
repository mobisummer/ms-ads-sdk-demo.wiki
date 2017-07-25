### Welcome to MS-ads-sdk wiki

> 中文说明[在此](#sdk概述)

---

## SDK Overview

### Terms & Definitions

|     Term     | Definition                               |
| :----------: | ---------------------------------------- |
|    token     | Identifier for an app                    |
| placementId  | Identifier for an ad placements AKA `placement id` |
| testDeviceId | A testing hash id for a device fetching test ad when using facebook or admob sdk |

### SDK Introduction

Ad SDK aims at helping developers with simple and fast ad integration. With Ad SDK, developers only need to take a few simple steps to complete integration of various types of ads. 

Currently, SDK supports:

1. **Banner**

     Banner ad is provided to dvelopers in the form of Android View. Developers can set its placement and size with great flexibility. 

2. **Interstitial**

    Interstitial ad is displayed in the form of an inserted UI (half screen dialog box or full-screen UI). Users need to interact with the UI before they go back to the app interface. 

3. **Half Window Interstitial**

    Half Window Interstitial ad is displayed in the form of an inserted UI (half window UI). Users need to interact with the UI before they go back to the app interface. 

4. **App Start**

    App Start ad is displayed in the form of an inserted UI (whold Window/Activity UI) with count down.

5. **Native Ads**

    Native ad is a type of ads customized by developers with ad materials (text, images) are provided.

### Tutorials

- [[Getting Started]]
- [[Initialize SDK]]
- [[Banners]]
- [[Interstitial]]
- [[Half Window Interstitial]]
- [[App Start]]
- [[Native Ads]]
- [[FAQ]]
- [[API Reference]]


---


## SDK概述

### 术语与定义

|      术语      | 含义                                    |
| :----------: | ------------------------------------- |
|    token     | 应用标识                                  |
| placementId  | 对应不同广告位的标识, 通常称为 `placement id`       |
| testDeviceId | 由facebook或admob的sdk生成的, 用以获取测试广告的哈希ID |

### SDK简介

广告SDK旨在帮助应用开发者简单，快捷的接入广告功能，应用开发者只需简单几步操作即可完成不同类型的广告接入。

目前SDK支持:

1. **横幅广告**

      条幅广告是以Android View的形式提供给应用开发者，开发者可以自定义其位置，大小。

2. **插屏广告**

    插屏广告是以插入型UI（半屏对话框或者全屏UI）的形式展现，用户需要完成该UI的交互之后才能回到应用界面。

3. **Window半屏广告**

    Window半屏广告是以插入型UI（半屏Window UI）的形式展现，用户需要完成该UI的交互之后才能回到应用界面。

4. **应用启动广告**

    应用启动广告是以带倒计时的全屏Window/Activity UI的形式展现，用户需要完成该UI的交互之后才能回到应用界面。

5. **原生广告**

    原生广告则是将广告素材（文字，图片等）提供给应用开发者，由开发者自定义其展现形式的广告。

   ​

### 教程

- [[新手入门]]
- [[SDK初始化]]
- [[横幅广告]]
- [[插屏广告]]
- [[Window半屏广告]]
- [[应用启动广告]]
- [[原生广告]]
- [[常见问题]]
- [[API说明]]


[integration-guide-pdf-link]: https://github.com/mobisummer/ms-ads-sdk-demo/releases
