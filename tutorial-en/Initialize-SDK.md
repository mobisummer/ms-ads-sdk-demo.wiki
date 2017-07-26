## Initialization

SDK **MUST be initialzed** correctly, or it may cause **error** ad request is processed.

First of all, you should add following `<meta-data>` to your app's `AndroidManifest.xml` below the node `<application>`：

```xml
<meta-data android:name="appKey" android:value="<Token>"/>
```

Then use `MSAdsSdk.start()` in `onCreate()` of `Application` to activate and initialize Ad SDK.

Example codes are listed below, for a complete example please refer to **[MSAdsSdkSampleApp.java][app-java]**

```java
public class MyApplication extends Application {
    @Override
    public void onCreate() {
        ...
        MsRichSdk.start(this);
    }
}
```

> Note:
> 1. If `Application` is not defined by the app, you need to derive one and define it in `AndroidManifest.xml`, please refer to **[AndroidManifest.xml][app-android-manifest-xml]**
> 2. `<Token>` is the unique id of your application in mobisummer, you can get it from your BD.


## Next Steps

- Follow our guide on [[Banners]] to add banner ads in your app.

- Follow our guide on [[Interstitial]] to add interstitial ads in your app.

- Follow our guide on [[Native Ads]] to add native ads in your app.

- See [[FAQ]] to know about the frequently asked questions.

- See [[API reference]] to explore all APIs in MS Ad SDK.


[app-java]: https://github.com/mobisummer/ms-ads-sdk-demo/blob/master/app/src/main/java/com/mbs/sdk/rich/ads/sample/MbsAdsSdkSampleApp.java
[app-android-manifest-xml]: https://github.com/mobisummer/ms-ads-sdk-demo/blob/master/app/src/main/AndroidManifest.xml#L10-L16
[mobisummer-manage-console-link]: http://www.mobisummer.com/
