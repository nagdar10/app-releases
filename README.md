# Repertoarium & Svirkomat — Android Releases

Zvanični Android APK fajlovi za **Repertoarium** i **Svirkomat** (Trusted Web Activity).

## Preuzimanje najnovije verzije

| Aplikacija | Web | Direktan download (uvijek najnovija verzija) |
|---|---|---|
| **Repertoarium** | https://repertoarium.com | [repertoarium.apk](https://github.com/nagdar10/app-releases/releases/latest/download/repertoarium.apk) |
| **Svirkomat** | https://svirkomat.com | [svirkomat.apk](https://github.com/nagdar10/app-releases/releases/latest/download/svirkomat.apk) |

Sve verzije i checksums: [Releases](https://github.com/nagdar10/app-releases/releases)

## Instalacija i ažuriranje (Android)

1. Klikni link iznad na telefonu da preuzmeš `.apk` fajl.
2. Otvori preuzeti fajl i potvrdi instalaciju *(ako Android prvi put pita, dozvoli instalaciju iz browsera)*.
3. **Ažuriranje:** Kada izađe nova verzija APK-a, samo preuzmi i instaliraj preko postojeće aplikacije — prijava i podaci ostaju sačuvani. *(Većina web ažuriranja na sajtu dolazi automatski bez potrebe za novim APK-om.)*

> **iPhone / iOS:** Otvori [repertoarium.com](https://repertoarium.com) ili [svirkomat.com](https://svirkomat.com) u Safariju → **Share** → **Add to Home Screen**.

## Objavljivanje nove verzije (za developera)

APK fajlovi se **ne commituju u git** — objavljuju se kao GitHub Release asseti iz `../repertoarium`:

```bash
cd ../repertoarium
make android-publish VERSION=1.0.0
```
