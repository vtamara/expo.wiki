
Following https://docs.expo.dev/tutorial/create-your-first-app/ worked out of the box for a web app:

Puede operar en varios modos

1. Local development of prototypes (no custom native code) and testin in android or iOS with expo-go.
2. Development build con EAS cloud para compilar
3. Development build with local building, requires the tools for Android or iOS.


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

