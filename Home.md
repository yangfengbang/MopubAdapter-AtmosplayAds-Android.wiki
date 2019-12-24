Welcome to the MopubAdapter-AtmosplayAds-Android wiki!

# OverView
The following instructions apply to publishers looking to mediate their Mopub inventory to the Atmosplay ad platform. This document provides instructions on how to integrate the Atmosplay SDK via Mopub. The Atmosplay SDK provides ad formats including Banner, Interstitial and Rewarded Video.

# Get Started

##  Integrate Atmosplay Ads SDK and Mopub SDK
Using Android Studio as an example, here are some major steps. Please refer to [Mopub SDK Integration Guide](https://developers.mopub.com/publishers/get-started/) when integrate Mopub.

## Add Atmosplay Ads SDK Dependence

Add dependence in the build.gradle file of app module:

```java
dependencies {
    ...
    // Atmosplay Ads dependency
    implementation 'com.atmosplayads:atmosplayads:3.0.0'
}
```

## Add Mopub Ads SDK Dependence

a. Add maven repository in the build.gradle, which locates in the root directory:

```java
maven { url "https://s3.amazonaws.com/moat-sdk-builds" }
```
And make it look like follows:
```java
allprojects {
    repositories {
        maven { url "https://s3.amazonaws.com/moat-sdk-builds" }
    }
}
```
b. Add dependence in the build.gradle file of app module
```java
dependencies {
    // Mopub dependency
    implementation('com.mopub:mopub-sdk:5.6.0@aar') {
        transitive = true
    }
}
```

## Add MoPub-used components in Manifest file

```java
<application>
    <activity
        android:name="com.mopub.mobileads.MoPubActivity"
        android:configChanges="keyboardHidden|orientation|screenSize" />
    <activity
        android:name="com.mopub.mobileads.MraidActivity"
        android:configChanges="keyboardHidden|orientation|screenSize" />
    <activity
        android:name="com.mopub.common.MoPubBrowser"
        android:configChanges="keyboardHidden|orientation|screenSize" />
    <activity
        android:name="com.mopub.mobileads.MraidVideoPlayerActivity"
        android:configChanges="keyboardHidden|orientation|screenSize" />
    <activity
        android:name="com.mopub.mobileads.RewardedMraidActivity"
        android:configChanges="keyboardHidden|orientation|screenSize" />
</application>
```

About integrating of Mopub, please refers to [Official Documentation](https://developers.mopub.com/publishers/android/integrate/)

## Import Atmosplay Ads Adapter into project 

1. Banner adapter: [AtmosplayAdsBanner.java](https://github.com/Atmosplay/MopubAdapter-AtmosplayAds-Android/blob/master/mopubadapter/src/main/java/com/atmosplayads/mopubadapter/AtmosplayAdsBanner.java)

2. Reward video adapter: [AtmosplayAdsRewardedVideo.java](https://github.com/Atmosplay/MopubAdapter-AtmosplayAds-Android/blob/master/mopubadapter/src/main/java/com/atmosplayads/mopubadapter/AtmosplayAdsRewardedVideo.java)

3. Interstitial adapter: [AtmosplayAdsInterstitial.java](https://github.com/Atmosplay/MopubAdapter-AtmosplayAds-Android/blob/master/mopubadapter/src/main/java/com/atmosplayads/mopubadapter/AtmosplayAdsInterstitial.java)

4. Util Class(which contains some common methods, such as parsing the json issued by Mopub, or converting the error code)：[AtmosplayAdsUtils.java](https://github.com/Atmosplay/MopubAdapter-AtmosplayAds-Android/blob/master/mopubadapter/src/main/java/com/atmosplayads/mopubadapter/AtmosplayAdsUtils.java)


Please ensure no errors after classes imported. Then record the path of package, e.g (com.atmosplayads.mopubadapter.AtmosplayAdsRewardedVideo) which is used to configure AtmosplayAds on MoPub.

This document only shows how to configure RewardVideo adapter, you can configure the interstitial adapter and Banner adapter by the same way.

> If you want to know more about Adapter and Request, please refer to the code sample in [DEMO](https://github.com/Atmosplay/MopubAdapter-AtmosplayAds-Android).

# [Mopub Configuration Guide](https://app.mopub.com/apps)

## Create New Mopub Ad Unit

a. Choose your app, click *New ad unit* button

![new add unit](imgs/img07.png)

b. Choose Rewarded video or Fullscreen when creating adunit, then click *Save* button, take Rewarded video as an example here

![Rewarded video](imgs/img08.png)

c. Obtain the new adunit ID

![Obtain new adunit ID](imgs/img09.png)

## Obtain the existed adunit ID

a. Choose your APP and enter adunit list. Click the adunit, and click *Edit an unit*, then choose *View code integration* button.

![view code integration](imgs/img10.png)

b. Obtain the adunit ID

![Obtain existed adunit ID](imgs/img11.png)

## Add Atmosplay Ads Network on [MoPub](https://app.mopub.com/networks)

a. Open Networks page, click *New network* button

![add a network](imgs/img12.png)

b. Click *Custom SDK Network* link

![custom native network](imgs/img13.png)

c. Enter the network name，like Atmosplay Ads Network

![Configuration](imgs/img14.png)
![Configuration](imgs/img14-2.png)

d. Enter Custom event class and Custom event class data
![Configuration](imgs/img14-3.png)
- for Banner:
	- custom event class should be `com.atmosplayads.mopubadapter.AtmosplayAdsBanner`
	- custom event class data should be
		`{"appId":"5C5419C7-A2DE-88BC-A311-C3E7A646F6AF","unitId":"F22F347B-3D57-0C70-0B13-EFCFDF402EBA"}`

- for RewardedVideo:
	- custom event class should be `com.atmosplayads.mopubadapter.AtmosplayAdsRewardedVideo`
	- custom event class data should be
    `{"appId":"5C5419C7-A2DE-88BC-A311-C3E7A646F6AF","unitId":"F22F347B-3D57-0C70-0B13-EFCFDF402EBA"}`

- for Interstitial:
	- custom event class should be `com.atmosplayads.mopubadapter.AtmosplayAdsInterstitial`
	- custom event class data should be
		`{"appId":"5C5419C7-A2DE-88BC-A311-C3E7A646F6AF","unitId":"19393189-C4EB-3886-60B9-13B39407064E"}`

> Note: Please remember to change test APP ID "5C5419C7-A2DE-88BC-A311-C3E7A646F6AF" to the APP ID you applied on Atmosplay Ads Platform, and change test Ad Unit ID "3FBEFA05-3A8B-2122-24C7-A87D0BC9FEEC" to the Ad Unit ID you applied on Atmosplay Ads Platform.

## Turn on Atmosplay Ads network on [MoPub](https://app.mopub.com/segments)

a.Open Segments page, and click Global Segment

![Global Segment](imgs/img15.png)

b.Find the app and adunit which have been integrated to Atmosplay Ads（as the MediationMopub in screenshot below), turn on Atmosplay Ads network(as the turn on button in screenshot below)

![Turn on](imgs/img16.png)

## Confirm the configuration of Atmosplay Ads

After step 6.2, the Atmosplay Ads network has been available already. Enter AdUnit Management page, the ad sources list will be shown as below if configuration is successful. If not, please check the setting according to the previous steps.

![Confirm the configuration of Atmosplay Ads](imgs/img17.png)

## Use MoPub to request Atmosplay Ads in project

You can get more code samples from Atmosplay Ads Demo. The main files work as follows:

As for [MainActivity](https://github.com/Atmosplay/MopubAdapter-AtmosplayAds-Android/blob/master/app/src/main/java/com/atmosplayads/mediationmopub/MainActivity.java), you can learn how to initialize mopub sdk as the mopub's [document](https://developers.mopub.com/docs/android/initialization/) said.

[RewardedVideoActivity](https://github.com/Atmosplay/MopubAdapter-AtmosplayAds-Android/blob/master/app/src/main/java/com/atmosplayads/mediationmopub/RewardedVideoActivity.java) is a rewarded video sample code. When you get your mopub an unitID, and make sure the [adapter](https://github.com/Atmosplay/MopubAdapter-AtmosplayAds-Android/blob/master/mopubadapter/src/main/java/com/atmosplayads/mopubadapter/AtmosplayAdsRewardedVideo.java) in your project, you will get rewarded video from Atmosplay Ads.

## Test
You are available to use the following ID when testing(not charge). Please switch to the ID you applied in production mode.

| OS      | Ad_Type        | App_ID                               | Ad_Unit_id                           |
| ------- | -------------- | ------------------------------------ | ------------------------------------ |
| Android |Banner|5C5419C7-A2DE-88BC-A311-C3E7A646F6AF|F22F347B-3D57-0C70-0B13-EFCFDF402EBA|
| Android | Rewarded video | 5C5419C7-A2DE-88BC-A311-C3E7A646F6AF | 3FBEFA05-3A8B-2122-24C7-A87D0BC9FEEC |
| Android | Interstitial   | 5C5419C7-A2DE-88BC-A311-C3E7A646F6AF | 19393189-C4EB-3886-60B9-13B39407064E |