## 接入指南

> 注意: 务必保证SDK已经初始化，请参考 [[SDK初始化]]

SDK以Window半屏UI的形式提供Window半屏广告。

Window半屏广告的使用代码示例如下，完整代码可以参考 **[HalfWindowInterstitialFragment.java][interstitial-java]**

```java
final InterstitialAd interstitial = new InterstitialAd(MainActivity.this);  
interstitial.setAdListener(new AdListener() {
    @Override
    public void onAdLoaded(Ad ad) {
        interstitial.show();
    }
    @Override
    public void onAdClosed(Ad ad) {
    }
    @Override
    public void onAdShowed(Ad ad) {
    }
    @Override
    public void onAdClicked(Ad ad) {
    }
    @Override
    public void onAdError(Ad ad, AdError adError) {
    }
});
// !! require SYSTEM_ALERT_WINDOW permission
AdRequestOption adRequestOption = AdRequestOption.newInterstitalBuilder()
												 .halfScreen()
												 .displayInWindow()
												 .withoutTimeout()
												 .build();
AdRequest request = AdRequest.newBuilder()
                            .placementId(PLACEMENT_ID)
                            .withOption(adRequestOption)
                            .build();
interstitial.loadAd(request);
```

> 注意:



> 1. 在`onAdLoaded`的时候要调用广告**InterstitialAd**的`show()`方法，否则广告不会展示



> 1. `<PlacementId>`为广告位的唯一标识，请从BD处获取

## DEMO

运行包含上述代码的[Demo项目][demo-project-link]，您应该会看到如下内容:

![Window半屏广告示例](https://github.com/mobisummer/ms-ads-sdk-demo/wiki/half-window-interstitial-sample.png)

## 后续步骤

- 查看 [[应用启动广告]] 以了解应用启动广告的接入

- 查看 [[常见问题]] 以了解接入过程中常见问题的解决方法

- 查看 [[API说明]] 以了解详细的API说明


[interstitial-java]: https://github.com/mobisummer/ms-ads-sdk-demo/blob/master/app/src/main/java/com/mbs/sdk/rich/ads/sample/HalfWindowInterstitialFragment.java
[demo-project-link]: https://github.com/mobisummer/ms-ads-sdk-demo
