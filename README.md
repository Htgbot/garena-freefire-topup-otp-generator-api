# garena-freefire-topup-otp-generator-api
Garena Free Fire OTP generator API for automated UID top-up systems. Generates secure 6-digit rotating codes using a Base32 key with a 180-second TOTP interval. Supports Garena regions like Sri Lanka, Singapore, Malaysia, Philippines, and Indonesia.

# 🔐 Garena Topup Center — OTP Generator

> **Secure TOTP generator for Garena UID top-up systems.**
> Built by [Harry](https://harry.lkdevs.com) · Powered by **HTG Digital Store**
> Public release — free for all to use under the MIT License.

---

## 📌 About

This is the official public OTP generator released by **HTG Digital Store** for use with automated Garena UID top-up systems. It generates a secure 6-digit rotating code every 180 seconds using HMAC-SHA1 and a Base32 secret key — compatible with Sri Lanka, Singapore, Malaysia, Philippines, and Indonesia Garena regions.

---

## 🌏 Supported Regions

| Flag | Country | Region Code |
|------|---------|-------------|
| 🇱🇰 | Sri Lanka | SL |
| 🇸🇬 | Singapore | SG |
| 🇲🇾 | Malaysia | MY |
| 🇵🇭 | Philippines | PH |
| 🇮🇩 | Indonesia | ID |

---

## ✨ Features

- **6-digit rotating OTP** — regenerates every 180 seconds automatically
- **Live countdown timer** — turns red in the last 30 seconds
- **One-click copy** — copies OTP to clipboard instantly
- **REST API mode** — single GET request, returns JSON
- **Fully responsive** — works on mobile, tablet, and desktop
- **Free & open** — MIT licensed, self-host anywhere

---

## ⚡ API

### Endpoint

```
GET https://harry.lkdevs.com/works/garena_topup_otp.php?key={YOUR_BASE32_KEY}
```

### cURL

```bash
curl "https://harry.lkdevs.com/works/garena_topup_otp.php?key=JBSWY3DPEHPK3PXP"
```

### JavaScript / Fetch

```javascript
const res  = await fetch('https://harry.lkdevs.com/works/garena_topup_otp.php?key=YOUR_KEY');
const data = await res.json();

console.log(data.otp);        // "482931"
console.log(data.valid_till); // 143  (seconds remaining)
console.log(data.interval);   // 180
```

### Python

```python
import requests

r    = requests.get('https://harry.lkdevs.com/works/garena_topup_otp.php', params={'key': 'YOUR_KEY'})
data = r.json()

print(data['otp'])        # 482931
print(data['valid_till']) # 143
```

### Node.js

```javascript
const https = require('https');

https.get('https://harry.lkdevs.com/works/garena_topup_otp.php?key=YOUR_KEY', res => {
  let body = '';
  res.on('data', c => body += c);
  res.on('end', () => {
    const data = JSON.parse(body);
    console.log(data.otp, data.valid_till);
  });
});
```

---

## 📦 API Reference

### Success — `HTTP 200`

```json
{
  "success":    true,
  "otp":        "482931",
  "valid_till": 143,
  "interval":   180
}
```

| Field | Type | Description |
|-------|------|-------------|
| `success` | bool | `true` on success |
| `otp` | string | 6-digit zero-padded code |
| `valid_till` | int | Seconds until this OTP expires |
| `interval` | int | Step length in seconds — always `180` |

### Error — `HTTP 400 / 422`

```json
{
  "success": false,
  "error":   "Invalid Base32 key"
}
```

| Error Message | Cause |
|---------------|-------|
| `Missing key` | `?key=` is empty or missing |
| `Invalid Base32 key` | Key contains non-Base32 characters |

### Response Headers

```
Content-Type: application/json; charset=utf-8
Access-Control-Allow-Origin: *
Cache-Control: no-store
```

CORS is fully open — call this from any frontend domain.

---

## 🔬 Algorithm

Custom TOTP variant with a **180-second time window**.

```
1.  raw_key = base32_decode(key)
2.  time    = floor(unix_timestamp / 180)
3.  t_bytes = int64_bigendian(time)                      ← 8 bytes
4.  hash    = hmac_sha1(message=t_bytes, key=raw_key)    ← 20 bytes
5.  index   = hash[19] % 16
6.  seq     = hash[index : index+4]
7.  number  = bigendian_int32(seq) & 0x7FFFFFFF
8.  otp     = zero_pad(number % 1000000, 6)
```

| Property | Standard TOTP | This Generator |
|----------|--------------|----------------|
| Time step | 30 seconds | **180 seconds** |
| HMAC | SHA1 | SHA1 |
| Digits | 6 | 6 |

---

## 🛒 HTG Digital Store — Full Automated Topup System

This OTP generator is a **public component** of the HTG Digital Store automated Garena UID top-up platform.

The **full system** (available on request) includes:

- Automated diamond top-up by Garena Player UID
- Multi-region support: Sri Lanka, Singapore, Malaysia, Philippines, Indonesia
- Real-time OTP verification pipeline
- Admin dashboard + reseller panel
- Webhook & REST API integration for bots, Telegram, WhatsApp automation
- Transaction logs and reporting

---

## 📞 Contact & Source Code

Want the full automated topup system source, integration help, or a custom build?

**Message Harry directly on WhatsApp:**

[![WhatsApp](https://img.shields.io/badge/WhatsApp-Message%20Admin-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/94756918599?text=Hi%20Harry%2C%20I%20found%20your%20Garena%20OTP%20Generator%20on%20GitHub%20and%20would%20like%20more%20info.)

📱 **+94 756 918 599**

Or visit: [harry.lkdevs.com](https://harry.lkdevs.com)

> You can also use the public API above to **build your own system** without needing the source.

---

## 🔒 Security Notes

- Keys are only sent to **your own hosted server** — nothing is logged externally.
- Always serve over **HTTPS** to prevent key interception in transit.
- Treat your Base32 secret key like a password — never share it publicly.

---

## 📄 License

```
MIT License

Copyright (c) 2024 Harry — harry.lkdevs.com / HTG Digital Store

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.
```

---

## 👤 Credits

| | |
|-|-|
| **Developer** | Harry — [harry.lkdevs.com](https://harry.lkdevs.com) |
| **Powered by** | HTG Digital Store |
| **Contact** | [WhatsApp +94 756 918 599](https://wa.me/94756918599) |
| **License** | MIT — free for personal & commercial use |
| **Regions** | Sri Lanka · Singapore · Malaysia · Philippines · Indonesia |

---

<div align="center">

**⭐ Star this repo if it helped you!**

Built with ❤️ by [Harry](https://harry.lkdevs.com) · [HTG Digital Store](https://htgtopup.com)

[![WhatsApp](https://img.shields.io/badge/WhatsApp-%2B94%20756%20918%20599-25D366?style=flat-square&logo=whatsapp&logoColor=white)](https://wa.me/94756918599?text=Hi%20Harry%2C%20I%20found%20your%20Garena%20OTP%20Generator%20on%20GitHub%20and%20would%20like%20more%20info.)

</div>

[![WhatsApp](https://img.shields.io/badge/WhatsApp-%2B94%20756%20918%20599-25D366?style=flat-square&logo=whatsapp&logoColor=white)](https://wa.me/94756918599?text=Hi%20Harry%2C%20I%20found%20your%20Garena%20OTP%20Generator%20on%20GitHub%20and%20would%20like%20more%20info.)

</div>
