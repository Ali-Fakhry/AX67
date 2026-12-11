# AX Group Smart Solutions — Hotspot Management System

**مجموعة إكس - الحلول الذكية المتكاملة | Integrated Smart Solutions & Technology**

نظام إدارة شبكات الهوتسبوت ونقاط الوصول (MikroTik RouterOS Hotspot Management) بهوية **AX Group Smart Solutions**.

---

## المميزات الرئيسية (Key Features)
- إدارة مستخدمي الهوتسبوت والباقات (Hotspot Users & Profiles Management).
- توليد وطباعة الكروت والقسائم (Voucher Generation & Thermal/Standard Printing) بشعار **AX Smart Solutions**.
- مراقبة الجلسات النشطة وحركة البيانات والتقارير المالية المباشرة (Live Reports & Traffic Monitor).
- إدارة الشعارات والهوية البصرية مباشرة من لوحة التحكم (`Upload Logo`).
- دعم كامل للتشغيل عبر خوادم الويب (Apache / Nginx / PHP) أو عبر حاويات Docker (`docker-compose.yml`).

---

## التشغيل السريع (Quick Start)

### عبر Docker
```bash
docker-compose up -d
```
ثم افتح المتصفح على الرابط: `http://localhost:8080`

### عبر استضافة PHP / خادم محلي
1. ارفع جميع ملفات المستودع إلى مجلد الاستضافة (`public_html` أو `www`).
2. تأكد من تفعيل صلاحيات الكتابة على ملفات الإعداد (`config.php`) ومجلد الشعارات.
3. سجل الدخول وقم بربط بيانات راوتر MikroTik (IP, API Port, Username, Password).

---

## الهوية البصرية (Brand Assets)
- `logo.png` — الشعار الرسمي الكامل لـ **AX Group Smart Solutions**.
- `favicon.png` — أيقونة النظام المعتمدة للمتصفح وشاشة تسجيل الدخول.
