#Windows exe/reflective DLL
```
## cross compile with wine && vcpp
```bash
cd client/sources
./buildenv.sh
./build.sh
```
you can also add the flag DEBUG=1 if you want the generated pupy exe to open a console and print debug tracebacks
#Android apk :
pupy apk for android is packaged with kivy and buildozer.  
##step 1:  
follow the instructions from https://kivy.org/docs/guide/packaging-android.html to install buildozer and kivy  
On kali 2.0 I used : 
```bash
apt-get install python-kivy zlib1g-dev cython
pip install buildozer
```
##step 2
```
cd client/android_sources
./build.sh
```