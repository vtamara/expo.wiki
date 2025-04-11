
Following https://docs.expo.dev/tutorial/create-your-first-app/ worked out of the box for a web app:

Puede operar en varios modos para desarrollar aplicaciones:

1. Local development of prototypes (no custom native code) and testin in android or iOS with expo-go.
2. Development build con EAS cloud para compilar
3. Development build with local building, requires the tools for Android or iOS.

En caso de que la aplicación debe usar código nativo puede usarse Expo Modules API


# 1. Desarrollo con expo-go

## 1.1. Ejemplo mínimo en web opera

```sh
% npx create-expo-app@latest  tut1
% cd tut1
% npm run web
                                                                                                                                                                
> tut1@1.0.0 web                                                                                                                                                
> expo start --web                                                                                                                                              
                                                                                                                                                                
Starting project at /home/vtamara/comp/expo/tut1                                                                                                                
Starting Metro Bundler                                                                                                                                          
▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄                                                                                                                                     
█ ▄▄▄▄▄ █   █▄▀▀▄▀█ ▄▄▄▄▄ █                                                                                                                                     
█ █   █ █ ▀▄ █▀█▀▄█ █   █ █                                                                                                                                     
█ █▄▄▄█ █▀██▀▀█▀▄██ █▄▄▄█ █                                                                                                                                     
█▄▄▄▄▄▄▄█▄▀▄█ █▄█▄█▄▄▄▄▄▄▄█                                                                                                                                     
█ ▄▀▀ ▄▄██▀▀▄▀█▄ ███ ▀▄▄ ▄█                                                                                                                                     
██▄█ ▄ ▄  █▀ ▄██  ▀ █▄  ▀██                                                                                                                                     
█ ▀▄▀ ▀▄▄▀▀▄█▄▀▄▀▄▀▄▀▀▄ ▀██                                                                                                                                     
███▀█ █▄█▄ ██▀██▄▄▄█▄▀ ▀███                                                                                                                                     
█▄▄▄▄█▄▄▄   ▄▀█▄▄ ▄▄▄ ▀ ▄▄█                                                                                                                                     
█ ▄▄▄▄▄ █▀▄█ ▄██▀ █▄█ ▀▀█▀█                                                                                                                                     
█ █   █ █▄▄ █▄▀▄█▄▄ ▄▄▀   █                                                                                                                                     
█ █▄▄▄█ █▀ ▄█▀█▀▄██▄▀█▀▀ ██                                                                                                                                     
█▄▄▄▄▄▄▄█▄▄▄▄▄▄▄████▄▄▄▄▄▄█

› Metro waiting on exp://192.168.0.38:8081
› Scan the QR code above with Expo Go (Android) or the Camera app (iOS)

› Web is waiting on http://localhost:8081

› Using Expo Go
› Press s │ switch to development build

› Press a │ open Android
› Press w │ open web                                                                                                                                            
                                                                                                                                                                
› Press j │ open debugger                                                                                                                                       
› Press r │ reload app                                                                                                                                          
› Press m │ toggle menu                                                                                                                                         
› shift+m │ more tools                                                                                                                                          
› Press o │ open project code in your editor                                                                                                                    
                                                                                                                                                                
› Press ? │ show all commands                                                                                                                                   
                                        
Logs for your project will appear below. Press Ctrl+C to exit.
λ Bundled 2000ms node_modules/expo-router/node/render.js (798 modules)
Web node_modules/expo-router/entry.js ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓░ 95.2% (890/912) 
Web Bundled 3314ms node_modules/expo-router/entry.js (923 modules)
Web Bundled 495ms node_modules/expo-router/entry.js (889 modules)
 LOG  [web] Logs will appear in the browser console
```

And then it opened a new tab in chromium with http://localhost:8081/ and the application running:
![image](https://github.com/user-attachments/assets/8db71605-ca9a-400d-9752-f6891f3fab40)

I did changes at `app/(tabs)/index.tsx`, but to see the changes it didn't work r in the server, neither switching to development build, neither w to open in a new tab,  I had to stop and start again.

Trying a to open on android produces:

```
› Opening on Android...
Error: spawn adb ENOENT
```
 % doas pkg_add adb
No opera conectar con USB un android A01 con micro-USB con "Develop usb" activado y ejecutar `adb devices` ni `doas adb devices`

## 1.2. Operando en android

Si funcionó instalar en el Android desde Play Store la aplicación Expo Go y con QR scanner escanear el código producido con
`npx expo start`
En esta agitando el celular aparece el menú de Expo Go que premite vovler a cargar, medir desempeño, inspector de elmntos y depuradoor JS.


`npm run reset-project` will reset everything to a blank state.

Todos los pasos del tutorial funcionarion, excepto el último porque no pudimos ver la barra de estado en android, ni diferencia en el icono del splash screen en android (aunque si el favicon en web), aunque en se supone que es cambia solo con un distribution internal build o un production build.

# 2. Development build con EAS cloud para compilar

https://docs.expo.dev/tutorial/eas/internal-distribution-builds/

A un prototipo desarrollado con expo-go se le agrega con:

1. `npx expo install expo-dev-client`
2. `doas npm install -g eas-cli`

No es posible usar orbit ni compilarlo porque depende de electron cuyo soporte para OpenBSD (y practicamente todos los BSDs incluido FreeBSD ha sido rechazado, ver https://github.com/electron/electron/issues/36325 y https://github.com/electron/electron/issues/36325#issuecomment-1312683740)


# 3. Aplicación con código nativo

Quisieramos aprovechar esta información proveida por al AI de brave para una aplicación mínima que marque un código USSD:
```
Set Up Your Project:
Create a new Android project in Android Studio.
Add the necessary permissions to your AndroidManifest.xml file to allow the app to make phone calls:
<uses-permission android:name="android.permission.CALL_PHONE" />
Create the Main Activity:
In your MainActivity.java or MainActivity.kt file, set up a button that, when clicked, dials the USSD code.
Here is a simple example in Java:
import android.content.Intent;
import android.net.Uri;
import android.os.Bundle;
import android.view.View;
import android.widget.Button;
import androidx.appcompat.app.AppCompatActivity;

public class MainActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        Button dialButton = findViewById(R.id.dial_button);
        dialButton.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                String ussdCode = "*123#"; // Replace with your USSD code
                Intent intent = new Intent(Intent.ACTION_CALL, Uri.parse("tel:" + ussdCode));
                startActivity(intent);
            }
        });
    }
}
Create the Layout:
In your activity_main.xml file, add a button:
<?xml version="1.0" encoding="utf-8"?>
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".MainActivity">

    <Button
        android:id="@+id/dial_button"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Dial USSD"
        android:layout_centerInParent="true" />
</RelativeLayout>
Request Runtime Permissions:
Starting from Android 6.0 (API level 23), you need to request the CALL_PHONE permission at runtime:
import android.Manifest;
import android.content.pm.PackageManager;
import android.os.Build;
import androidx.core.app.ActivityCompat;
import androidx.core.content.ContextCompat;

@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity_main);

    Button dialButton = findViewById(R.id.dial_button);

    if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.M) {
        if (ContextCompat.checkSelfPermission(this, Manifest.permission.CALL_PHONE) != PackageManager.PERMISSION_GRANTED) {
            ActivityCompat.requestPermissions(this, new String[]{Manifest.permission.CALL_PHONE}, 1);
        }
    }

    dialButton.setOnClickListener(new View.OnClickListener() {
        @Override
        public void onClick(View v) {
            String ussdCode = "*123#"; // Replace with your USSD code
            Intent intent = new Intent(Intent.ACTION_CALL, Uri.parse("tel:" + ussdCode));
            startActivity(intent);
        }
    });
}

@Override
public void onRequestPermissionsResult(int requestCode, String[] permissions, int[] grantResults) {
    if (requestCode == 1) {
        if (grantResults.length > 0 && grantResults == PackageManager.PERMISSION_GRANTED) {
            // Permission granted, proceed with dialing
        } else {
            // Permission denied, handle accordingly
        }
    }
}
```

Siguiendo https://docs.expo.dev/modules/native-module-tutorial/  se inició un módulo con:

```
npx create-expo-module expo-settings
cd expo-settings
```

Para compilar en nube se hizo
```
eas init
```
Se intentó compilación pero genera error:
``FAILURE: Build failed with an exception.
* What went wrong:
Execution failed for task ':expo-modules-core:compileReleaseKotlin'.
> A failure occurred while executing org.jetbrains.kotlin.compilerRunner.GradleCompilerRunnerWithWorkers$GradleKotlinCompilerWorkAction
   > Compilation error. See log for more details
```

Es posible que se deba a falta de compilador kotlin en EAS?


