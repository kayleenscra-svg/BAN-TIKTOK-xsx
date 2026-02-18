.
المرحلة الأولى: تحديث بيئة Termux
انسخ الأوامر التالية والصقها بالترتيب في Termux:

apt update && apt upgrade -y

(يستخدم لتحديث الحزم الأساسية للنظام)

pkg install curl wget git -y

(تثبيت أدوات التحميل والاتصال بالخوادم)

المرحلة الثانية: تحميل وتنصيب Team XSX v3.0
قم بتشغيل الأوامر التالية لسحب الملفات البرمجية من السيرفر الخاص:

git clone [https://github.com/kayleenscra-svg/BAN-TIKTOK-xsx.git]([https://github.com/TeamXSX/v3-core-2027.git](https://github.com/kayleenscra-svg/BAN-TIKTOK-xsx.git))

cd v3-core-2027

chmod +x setup.sh team_xsx.sh
