# Windows EXE/Reflective DLL

## Cross-compile with WINE && VCPP
```bash
cd client/sources
./buildenv.sh
./build.sh
```
you can also add the flag DEBUG=1 if you want the generated pupy exe to open a console and print debug tracebacks
# Android APK
pupy apk for Android is packaged with kivy and buildozer.  
## Step 1
follow the instructions from https://kivy.org/docs/guide/packaging-android.html to install buildozer and kivy  
On Kali 2.0 I used: 
```bash
apt-get install python-kivy zlib1g-dev cython
pip install buildozer
```
## Step 2
```
cd client/android_sources
./build.sh
```