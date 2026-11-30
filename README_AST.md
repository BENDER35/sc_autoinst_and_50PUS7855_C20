# Autoinstalador Android — Philips 50PUS7855/12 (`sc_autoinst_and_50PUS7855_C20`)

La mesma estructura que los autoinstaladores `sc_autoinst_*_C20`, aplicada a un
**dispositivu Android concretu de la rede llocal**: Philips 50PUS7855/12 (192.168.1.28).

- **Tipu:** Android TV
- **MAC:** `68:07:0a:60:a5:fe`
- **Evidencia:** mDNS mt5887.local + servicio _philipstv_rpc._tcp (6_50PUS7855/12) en el puerto 1925
- **Perfil:** android-tv — Perfil Android TV: munchos apps de móvil nun tienen versión pa TV; el plan propón alternatives y rique confirmación en pantalla.

**Idiomas:** [Español](README.md) · [English](README_EN.md) · [Asturianu](README_AST.md)

**Espejos:** [GitHub](https://github.com/BENDER35/sc_autoinst_and_50PUS7855_C20) · [GitLab](https://gitlab.com/BENDER_5000/sc_autoinst_and_50PUS7855_C20) · [Cómo funciona el espejo](docs/MIRROR.md)

## Qué fai

1. **Inventariu.** [`inventory/apps.json`](inventory/apps.json) traduz les
   897 aplicaciones del PC d'orixe a equivalentes Android.
2. **Catálogu.** [`catalog/mapping.tsv`](catalog/mapping.tsv) tien 138
   regles d'equivalencia.
3. **Dispositivu.** [`inventory/dispositivo.json`](inventory/dispositivo.json)
   guarda IP, MAC, tipu y evidencia del descubrimientu pasivu.
4. **Plan seguru.** `--plan` calcula espaciu, API y tiendes **ensin instalar nada**.
5. **Aplicación opcional.** `--apply` instala paquetes Termux y abre les fichs
   de tienda pa confirmación manual.

## Usu rápidu

```bash
python3 tools/verify_catalog.py catalog/mapping.tsv
pkg install python git
git clone https://github.com/BENDER35/sc_autoinst_and_50PUS7855_C20.git
cd sc_autoinst_and_50PUS7855_C20
bash scripts/auto_install_android.sh --plan
```

Android nun permite instalar apps d'usuariu de forma silenciosa. El script
nun saltar esa restricción.

## Llicencia

MIT. Mira [`LICENSE`](LICENSE).
