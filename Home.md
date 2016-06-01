Welcome to the CordovarForAndroid wiki!
- Sửa các đường dẫn của file project android và project Gwt trong comlile.sh
- Nếu gặp lỗi không tìm thấy các gói trong file java:
+ Vào folder nơi cài đặt Gwt copy 2 thư viện : gwt-dev.jar,gwt-user.jar vào forder lib của Project Gwt ,
+ Nếu lỗi biến ANDROID_HOME và PATH:
Mở file terminal: sudo gedit ~/.bashrc
Thêm hai dòng này vào cuối : 
export ANDROID_HOME="/usr/lib/android-sdk/"
export PATH="${PATH}:${ANDROID_HOME}tools/:${ANDROID_HOME}platform-tools/"
source ~/.bashrc