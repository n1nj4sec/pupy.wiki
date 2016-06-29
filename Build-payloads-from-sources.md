#Windows exe/reflective DLL
There are the big steps in order to compile the x86 or x64 pupy payloads for windows (both exe and reflective dll) 
## install the dependencies
- GNU make
- [Visual C++ for python 2.7](https://www.microsoft.com/en-us/download/details.aspx?id=44266)  
- python 2.7 (x86 if you want to compile the x86 template and adm64 if you want to compile the amd64 template)
- pupy dependencies (rpyc, pyaml, pycrypto) (according to the python version installed)  

## generate the python library zip to embed : 
```
python build_library_zip.py x86
or
python build_library_zip.py x64
```
## compile with GNU make
```
make ARCH=x86
or
make ARCH=x64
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