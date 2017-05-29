Welcome to the MyAndroidPlan wiki!
Тренируемся вставка кода
`<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.example.a888.myapplication1"
    android:installLocation="auto"
    android:revisionCode="1"
    android:sharedUserId="1"
    android:sharedUserLabel="@color/colorAccent"
    android:versionName="1.0"
    android:versionCode="1"
    >
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>

    <permission android:name="a1"></permission>
----Поддержка экранов----
    <supports-screens
        android:smallScreens="false"
        android:largeScreens="true"
        android:normalScreens="true"
        android:anyDensity="false"
        android:xlargeScreens="false"/>


    <uses-sdk android:maxSdkVersion="21"
     android:minSdkVersion="17"
     android:targetSdkVersion="19" />

    <uses-configuration android:reqFiveWayNav="true"></uses-configuration>
    <uses-feature android:name="android.hardware.camera2" ></uses-feature>



    <application
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:roundIcon="@mipmap/ic_launcher_round"
        android:supportsRtl="true"
        android:theme="@style/AppTheme">
        <activity android:name=".MainActivity">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />

                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>

</manifest>`
