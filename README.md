<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# تشفير

**التجزئة والتشفير والتواقيع والاتفاق على المفاتيح وحفظ كلمات المرور**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

**العربية** · [English](docs/en/README.md)

</div>

<div dir="rtl">

خوارزميات تشفير معيارية مكتوبة بالسلطان دون مكتبة خارجية. والتوقيع والاتفاق على المفاتيح والتشفير المستوثق مكتوبة بحيث لا يعتمد زمنها على المفتاح السري.

## الميزات

- التجزئة: SHA-256 وSHA-384 وSHA-512 وBLAKE2b
- التشفير المستوثق: AES-GCM وChaCha20-Poly1305
- التواقيع: Ed25519 وECDSA على P-256 وP-384 وRSA
- الاتفاق على المفاتيح: X25519 وECDH على P-256 وP-384
- حفظ كلمات المرور: Argon2id وscrypt وbcrypt
- استيثاق الرسائل واشتقاق المفاتيح: HMAC وHKDF وPBKDF2

## التثبيت

باستعمال [سوباكس](https://github.com/sultan-language/supax)، من دليل المشروع:

<div dir="ltr">

```sh
supax add crypto
```

</div>

## الوحدات

| الوحدة | الاسم الإنجليزي | المحتوى |
|---|---|---|
| `تشفير.شا256` | `crypto.sha256` | تجزئة SHA-256 |
| `تشفير.شا512` | `crypto.sha512` | تجزئة SHA-512 وSHA-384 |
| `تشفير.بليك2ب` | `crypto.blake2b` | تجزئة BLAKE2b بمفتاح أو دونه |
| `تشفير.ملخص` | `crypto.digest` | اختيار دالة التجزئة وقت التنفيذ، وHMAC وHKDF وPBKDF2 |
| `تشفير.أيس_جي_سي_إم` | `crypto.aes_gcm` | تشفير AES-GCM |
| `تشفير.تشاتشا20_بولي1305` | `crypto.chacha20_poly1305` | تشفير ChaCha20-Poly1305 |
| `تشفير.إد25519` | `crypto.ed25519` | تواقيع Ed25519 |
| `تشفير.إي_سي_دي_إس_إيه` | `crypto.ecdsa` | تواقيع ECDSA واتفاق ECDH |
| `تشفير.آر_إس_إيه` | `crypto.rsa` | التحقق من تواقيع RSA، والتوقيع بـ PSS |
| `تشفير.إكس25519` | `crypto.x25519` | اتفاق X25519 |
| `تشفير.كلمات_مرور` | `crypto.password` | Argon2 وscrypt وbcrypt |
| `تشفير.أيس` | `crypto.aes` | مشفر الكتل AES |
| `تشفير.شا1` | `crypto.sha1` | SHA-1 للصيغ القديمة فقط |
| `تشفير.دي_إي_إس` | `crypto.des` | فك Triple DES للصيغ القديمة فقط |
| `تشفير.آر_سي2` | `crypto.rc2` | فك RC2 للصيغ القديمة فقط |
| `تشفير.أعداد_كبيرة` | `crypto.bignum` | حساب ثابت العرض لـ RSA والمنحنيات الإهليلجية |
| `تشفير.حقل25519` | `crypto.field25519` | حساب الحقل لـ Ed25519 وX25519 |
| `تشفير.كلمات` | `crypto.words` | أدوات كلمات من 32 بتا |
| `تشفير.كلمات64` | `crypto.words64` | أدوات كلمات من 64 بتا |

## ملاحظات

- لم تخضع هذه الحزمة لتدقيق أمني مستقل.
- لا تشفر رسالتين بالمفتاح والرقم الفريد نفسيهما.
- SHA-1 وTriple DES وRC2 مكسورة أو متقادمة، وهي هنا لقراءة ملفات المفاتيح القديمة فقط.
- تؤخذ المفاتيح والأملاح العشوائية من `المكتبة.عشوائية.النظام` في المكتبة القياسية.

## الاعتماديات

تثبت تلقائيا: [bigint](https://github.com/supax0/bigint)، [data_encoding](https://github.com/supax0/data_encoding)

## الترخيص

[MIT](LICENSE)

</div>
