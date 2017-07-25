## Integration Guide

> Note: Be sure that SDK is **initialzed** correctly, see [[Initialize SDK]].

Half WindowInterstitial ad is displayed in the form of an inserted UI (half window UI).

Example codes are listed below, for a complete example please refer to **[HalfWindowInterstitialFragment.java][interstitial-java]**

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

> NOTE:



> 1. You should invoke `show()` of **InterstitialAd** when `onAdLoaded` is called back, or Interstitial will not show correctly



> 1. `<PlacementId>` is a unique id for the ad placement, please get it from your BD

## DEMO

Once you run the [demo project][demo-project-link] and show the interstitial ad, you should see something like this:

![half-window-interstitial-example](https://github.com/mobisummer/ms-ads-sdk-demo/wiki/half-window-interstitial-sample.png)

## Next Steps

- Follow our guide on [[App Start]] to add App Start ads in your app.

- See [[FAQ]] to know about the frequently asked questions.

- See [[API reference]] to explore all APIs in Ad SDK.


[interstitial-java]: https://github.com/mobisummer/ms-ads-sdk-demo/blob/master/app/src/main/java/com/mbs/sdk/rich/ads/sample/HalfWindowInterstitialFragment.java
[demo-project-link]: https://github.com/mobisummer/ms-ads-sdk-demo
