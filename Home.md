# Splash Screen Oluşturma
1.  750 x 1280 Boyutunda Splash Screen ekranı tasarlayın ve http://apetools.webprofusion.com/tools/imagegorilla generate edin.
2. İnen dosyada Android\res dizilimine gelin.
3. Android Projemizde app\src\main\res dizilimine gidin.
* İnen dosyada Android\res dizilimine
  * drawable-land-hdpi
  * drawable-land-mdpi
  * drawable-land-ldpi
  * drawable-land-xhdpi
  * drawable-land-xxhdpi
  * drawable-land-xxxhdpi

 dosyalarını kopyalayın.

4. Kendi projemize yapıştırın.

5. Android Studio açın res> drawable> screen.png (6) gelmiş olur.

res> drawable> New> Drawable resource file> File name: splash olan drawable içinde splash.xml dosyasını oluşturun.
## splash.xml
``` xml
<?xml version="1.0" encoding="utf-8"?>
<selector xmlns:android="http://schemas.android.com/apk/res/android">
    <item>
        <bitmap android:src="@drawable/splash" android:gravity="fill" />
    </item>
</selector>
```
yazın.

6. res> values> styles.xml açın aşağıdaki style kodunu ekleyin.
## styles.xml
``` xml
    <style name="splashTheme" parent="Theme.AppCompat.NoActionBar">
        <item name="android:windowBackground">@drawable/splash</item>
    </style>
```

7. manifests> AndroidManifest.xml Dosyasına gidin.
## AndroidManifest.xml
``` xml
<activity android:name=".MainActivity">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />

                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
</activity>
```
Yukarıdaki `<activity android:name=".MainActivity">` kodunu `<activity android:name=".SplashActivity">` olarak değiştirin.
## Yeni AndroidManifest.xml
``` xml 
<activity android:name=".SplashActivity">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />

                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
</activity>
```

8. Tema ekleme
 <activity> bloğuna ` android:theme="@style/SplahTheme"` ekleyin.
## Tema Eklenen AndroidManifest.xml
``` xml 
 <activity android:name=".SplashActivity" android:theme="@style/SplahTheme"> 
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />

                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
</activity>
```

9. SplashActivity.Java Oluşturun. Intent ile MainActivity gönderin.

## SplashActivity.Java
``` java
package com.example.can.catchtheeric;
import android.content.Intent;
import android.os.Bundle;
import android.support.annotation.Nullable;
import android.support.v7.app.AppCompatActivity;

public class SplashActivity extends AppCompatActivity {
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        Intent intent = new Intent(this,MainActivity.class);
        startActivity(intent);
        finish();
    }
}
```
