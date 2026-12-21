# rutina-android-build

package ru.rutina.app;

import android.app.*;
import android.content.*;
import android.content.pm.PackageManager;
import android.os.*;
import android.webkit.*;
import android.view.*;
import android.graphics.Color;

public class MainActivity extends Activity {
    WebView web;

    @Override
    public void onCreate(Bundle b) {
        super.onCreate(b);

        if (Build.VERSION.SDK_INT >= 33 &&
                checkSelfPermission("android.permission.POST_NOTIFICATIONS")
                != PackageManager.PERMISSION_GRANTED) {
            requestPermissions(
                    new String[]{"android.permission.POST_NOTIFICATIONS"},
                    12
            );
        }

        createChannel();

        web = new WebView(this);
        web.setBackgroundColor(Color.rgb(255, 241, 223));
        web.getSettings().setJavaScriptEnabled(true);
        web.getSettings().setDomStorageEnabled(true);
        web.addJavascriptInterface(new ReminderBridge(this), "AndroidReminder");
        web.loadUrl("file:///android_asset/index.html");

        setContentView(web);
    }

    void createChannel() {
        if (Build.VERSION.SDK_INT >= 26) {
            NotificationChannel c = new NotificationChannel(
                    "rutina_reminders",
                    "Напоминания Рутина",
                    NotificationManager.IMPORTANCE_HIGH
            );

            c.setDescription("Напоминания о запланированных делах");

            getSystemService(NotificationManager.class)
                    .createNotificationChannel(c);
        }
    }

    @Override
    public void onBackPressed() {
        if (web != null && web.canGoBack()) {
            web.goBack();
        } else {
            super.onBackPressed();
        }
    }
}
