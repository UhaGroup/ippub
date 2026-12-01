# ippub.ir — Free Public IP & Geolocation API

[English](#english) | [فارسی](#فارسی)

![HTTPS](https://img.shields.io/badge/HTTPS-Supported-brightgreen)
![Auth](https://img.shields.io/badge/Auth-No%20API%20Key-blue)
![Format](https://img.shields.io/badge/Format-Text%20%7C%20JSON-orange)
![Price](https://img.shields.io/badge/Price-Free-success)

---

## English

**ippub.ir** is a fast, free, and lightweight public IP lookup service and API. It allows developers, sysadmins, and scripts to instantly retrieve their public IP address and connection details (country, city, region, ASN, subnet, timezone, and coordinates) with **no registration** and **no API key** required.

🌐 **Website:** [https://ippub.ir](https://ippub.ir)

### ✨ Features
- **Zero Authentication:** Ready to use immediately without API keys or sign-up.
- **Plain Text & JSON:** Choose between a minimal plain-text IP response or detailed JSON metadata.
- **Rich Connection Metadata:** Includes IPv4, numeric IP, country, city, region, ISP/ASN, subnet, timezone, and geolocation coordinates.
- **Script & Terminal Friendly:** Ideal for `curl`, shell scripts, DevOps pipelines, and web applications.

### 🚀 API Endpoints

| Method | Endpoint | Description | Response Format |
| :--- | :--- | :--- | :--- |
| `GET` | `https://ippub.ir/ip` | Returns only your public IP address | `text/plain` |
| `GET` | `https://ippub.ir/json` | Returns full IP & connection details | `application/json` |

### 💻 Usage Examples

#### cURL (Terminal)
Get only your public IP address:
```bash
curl https://ippub.ir/ip
```
**Output:**
```text
203.0.113.42
```

Get full connection details in JSON:
```bash
curl https://ippub.ir/json
```

#### JavaScript (Fetch)
```javascript
fetch('https://ippub.ir/json')
  .then((res) => res.json())
  .then((data) => console.log(data))
  .catch((err) => console.error('Error:', err));
```

#### Python (Requests)
```python
import requests

# Plain text IP
ip = requests.get("https://ippub.ir/ip").text.strip()
print("Public IP:", ip)

# Full JSON details
info = requests.get("https://ippub.ir/json").json()
print("Connection Info:", info)
```

#### PHP (cURL)
```php
<?php
$response = file_get_contents('https://ippub.ir/json');
$data = json_decode($response, true);
print_r($data);
```

### 📄 Example JSON Response
*(Note: Fields represent the connection details displayed on `ippub.ir`)*
```json
{
  "ip": "203.0.113.42",
  "country": "Iran",
  "region": "Tehran",
  "city": "Tehran",
  "asn": "AS12345 Example ISP",
  "subnet": "203.0.113.0/24",
  "timezone": "Asia/Tehran",
  "coordinates": "35.6892, 51.3890"
}
```

### ❓ Notes
- Geolocation data is estimated from IP databases and is typically accurate at the city or regional level.
- If you are using a VPN or proxy, the IP and location of the VPN/proxy server will be returned.

### 👨‍💻 Credits
Developed with ❤️ by **Uha Developers Group** ([uhagroup.ir](https://uhagroup.ir)).

---

<div dir="rtl">

## فارسی

**ippub.ir** یک سرویس و API سریع، رایگان و سبک برای نمایش آی‌پی عمومی و اطلاعات اتصال اینترنت است. توسعه‌دهندگان و مدیران سیستم می‌توانند بدون نیاز به ثبت‌نام و بدون کلید API، آی‌پی عمومی و مشخصات شبکه (کشور، شهر، استان، ارائه‌دهنده/ASN، ساب‌نت، منطقه زمانی و مختصات جغرافیایی) را دریافت کنند.

🌐 **وب‌سایت:** [https://ippub.ir](https://ippub.ir)

### ✨ ویژگی‌ها
- **بدون نیاز به احراز هویت:** استفاده آنی بدون ثبت‌نام و بدون API Key.
- **خروجی متن ساده و JSON:** امکان دریافت فقط آی‌پی به‌صورت متن ساده یا دریافت اطلاعات کامل در قالب JSON.
- **اطلاعات کامل اتصال:** شامل آی‌پی عمومی (IPv4)، آی‌پی عددی، کشور، شهر، استان/منطقه، ارائه‌دهنده (ASN)، ساب‌نت، منطقه زمانی و مختصات.
- **مناسب برای ترمینال و اسکریپت‌ها:** ایده‌آل برای `curl`، اسکریپت‌های شل، DevOps و اپلیکیشن‌های وب.

### 🚀 اندپوینت‌های API

| متد | آدرس (Endpoint) | توضیحات | فرمت خروجی |
| :--- | :--- | :--- | :--- |
| `GET` | `https://ippub.ir/ip` | دریافت فقط آی‌پی عمومی | `text/plain` |
| `GET` | `https://ippub.ir/json` | دریافت اطلاعات کامل اتصال | `application/json` |

### 💻 مثال‌های کاربردی

#### ترمینال (cURL)
دریافت فقط آی‌پی عمومی:
</div>

```bash
curl https://ippub.ir/ip
```

<div dir="rtl">
دریافت اطلاعات کامل به‌صورت JSON:
</div>

```bash
curl https://ippub.ir/json
```

<div dir="rtl">

#### جاوااسکریپت (Fetch)
</div>

```javascript
fetch('https://ippub.ir/json')
  .then((res) => res.json())
  .then((data) => console.log(data))
  .catch((err) => console.error('Error:', err));
```

<div dir="rtl">

#### پایتون (Requests)
</div>

```python
import requests

# دریافت فقط آی‌پی
ip = requests.get("https://ippub.ir/ip").text.strip()
print("Public IP:", ip)

# دریافت اطلاعات کامل JSON
info = requests.get("https://ippub.ir/json").json()
print("Connection Info:", info)
```

<div dir="rtl">

#### پی‌اچ‌پی (PHP)
</div>

```php
<?php
$response = file_get_contents('https://ippub.ir/json');
$data = json_decode($response, true);
print_r($data);
```

<div dir="rtl">

### ❓ نکات مهم
- موقعیت مکانی از روی پایگاه‌داده‌های جغرافیایی آی‌پی تخمین زده می‌شود و معمولاً در حد شهر یا منطقه دقت دارد.
- در صورت استفاده از VPN یا پروکسی، آی‌پی و موقعیت سرور واسط نمایش داده می‌شود.

### 👨‍💻 توسعه‌دهنده
توسعه داده شده با ❤️ توسط **گروه برنامه‌نویسان یوها** ([uhagroup.ir](https://ippub.ir)).

</div>
