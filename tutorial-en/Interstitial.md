## Integration Guide

> Note: Be sure that SDK is **initialzed** correctly, see [[Initialize SDK]].

Interstitial ad is displayed in the form of an inserted UI (half screen dialog box or full-screen UI).

Example codes are listed below, for a complete example please refer to **[InterstitialFragment.java][interstitial-java]**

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
AdRequest adRequest = AdRequest.newBuilder()
        .placementId(<PlacementId>)
        .build();
interstitial.loadAd(adRequest);
```

> NOTE:


> 1. You should invoke `show()` of **InterstitialAd** when `onAdLoaded` is called back, or Interstitial will not show correctly


> 1. `<PlacementId>` is a unique id for the ad placement, please get it from your BD

## DEMO

Once you run the [demo project][demo-project-link] and show the interstitial ad, you should see something like this:

![interstitial-example](https://github.com/mobisummer/ms-ads-sdk-demo/wiki/interstitial-example.png)

## Next Steps

- Follow our guide on [[Half Window Interstitial]] to add Half Window Interstitial ads in your app.

- See [[FAQ]] to know about the frequently asked questions.

- See [[API reference]] to explore all APIs in Ad SDK.


[interstitial-java]: https://github.com/mobisummer/ms-ads-sdk-demo/blob/master/app/src/main/java/com/mbs/sdk/rich/ads/sample/InterstitialFragment.java
[demo-project-link]: https://github.com/mobisummer/ms-ads-sdk-demo
