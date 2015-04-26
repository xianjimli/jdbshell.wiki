```
cd hello-jni
android update project -p . -t android-18
cd jni/
ndk-build NDK_DEBUG=1
cd ..
ant debug install

ndk-gdb --start


source libs/armeabi-v7a/gdb.setup


```