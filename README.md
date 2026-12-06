name: Build BourseYar APK

on:
  workflow_dispatch: {}

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Java
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: "17"

      - name: Setup Android SDK
        uses: android-actions/setup-android@v3

      - name: Create project
        run: |
          mkdir -p app/src/main/java/com/bourseyar/app

          cat > settings.gradle <<'EOF'
          pluginManagement {
              repositories {
                  google()
                  mavenCentral()
                  gradlePluginPortal()
              }
          }
          dependencyResolutionManagement {
              repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
              repositories {
                  google()
                  mavenCentral()
              }
          }
          rootProject.name = "BourseYar"
          include ':app'
          EOF

          cat > build.gradle <<'EOF'
          plugins {
              id 'com.android.application' version '8.7.3' apply false
          }
          EOF

          cat > app/build.gradle <<'EOF'
          plugins {
              id 'com.android.application'
          }
          android {
              namespace 'com.bourseyar.app'
              compileSdk 35
              defaultConfig {
                  applicationId 'com.bourseyar.app'
                  minSdk 23
                  targetSdk 35
                  versionCode 1
                  versionName '1.0'
              }
          }
          EOF

          cat > app/src/main/AndroidManifest.xml <<'EOF'
          <manifest xmlns:android="http://schemas.android.com/apk/res/android">
              <application
                  android:theme="@android:style/Theme.Material.Light.NoActionBar"
                  android:label="بورس‌یار هوشمند">
                  <activity android:name=".MainActivity" android:exported="true">
                      <intent-filter>
                          <action android:name="android.intent.action.MAIN"/>
                          <category android:name="android.intent.category.LAUNCHER"/>
                      </intent-filter>
                  </activity>
              </application>
          </manifest>
          EOF

          cat > app/src/main/java/com/bourseyar/app/MainActivity.java <<'EOF'
          package com.bourseyar.app;

          import android.app.Activity;
          import android.os.Bundle;
          import android.graphics.Color;
          import android.view.Gravity;
          import android.widget.LinearLayout;
          import android.widget.TextView;

          public class MainActivity extends Activity {
              @Override
              public void onCreate(Bundle savedInstanceState) {
                  super.onCreate(savedInstanceState);

                  LinearLayout box = new LinearLayout(this);
                  box.setOrientation(1);
                  box.setGravity(Gravity.CENTER);
                  box.setPadding(24, 24, 24, 24);
                  box.setBackgroundColor(Color.rgb(245,247,250));

                  TextView title = new TextView(this);
                  title.setText("بورس‌یار هوشمند");
                  title.setTextSize(28);
                  title.setTextColor(Color.rgb(20,70,120));
                  title.setGravity(Gravity.CENTER);

                  TextView info = new TextView(this);
                  info.setText("دستیار بورس ایران\n\nسرمایه: ۱۰۰ میلیون تومان\n\nتحلیل روزانه و کوتاه‌مدت\nنقطه ورود و حد ضرر\nهدف اول و دوم فروش\n\nنسخه آزمایشی");
                  info.setTextSize(19);
                  info.setTextColor(Color.DKGRAY);
                  info.setGravity(Gravity.CENTER);
                  info.setPadding(10,40,10,10);

                  box.addView(title);
                  box.addView(info);
                  setContentView(box);
              }
          }
          EOF

      - name: Build APK
        run: |
          gradle --no-daemon assembleDebug

      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: BourseYar-APK
          path: app/build/outputs/apk/debug/app-debug.apk
