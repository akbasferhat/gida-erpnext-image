# gida-erpnext-image

Gıda ERPNext sunucusu için Docker imajı: ERPNext v16 + Webshop.

- Sürümler `apps.json` (ERPNext, Webshop) ve workflow'daki `FRAPPE_BRANCH` ile sabitlenir.
- Derleme: Actions → "Build ERPNext + Webshop image" → Run workflow (ya da `apps.json` değişince otomatik).
- Çıktı: `ghcr.io/akbasferhat/gida-erpnext:v16-webshop`

Dokploy ortam değişkenleri:

```
IMAGE_NAME=ghcr.io/akbasferhat/gida-erpnext
VERSION=v16-webshop
```
