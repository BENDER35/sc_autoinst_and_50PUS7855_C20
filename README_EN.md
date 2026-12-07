# Android autoinstaller — Philips 50PUS7855/12 (`sc_autoinst_and_50PUS7855_C20`)

Same structure as the `sc_autoinst_*_C20` autoinstallers, applied to a specific
**Android device on the local network**: Philips 50PUS7855/12 (192.168.1.28).

- **Type:** Android TV
- **MAC:** `68:07:0a:60:a5:fe`
- **Detection evidence:** mDNS mt5887.local + servicio _philipstv_rpc._tcp (6_50PUS7855/12) en el puerto 1925
- **Profile:** android-tv — Android TV profile: many phone apps have no TV version; the plan suggests alternatives and needs on-screen confirmation.

**Idiomas:** [Español](README.md) · [English](README_EN.md) · [Asturianu](README_AST.md)

**Espejos:** [GitHub](https://github.com/BENDER35/sc_autoinst_and_50PUS7855_C20) · [GitLab](https://gitlab.com/BENDER_5000/sc_autoinst_and_50PUS7855_C20) · [Cómo funciona el espejo](docs/MIRROR.md)

## What it does

1. **Inventory.** [`inventory/apps.json`](inventory/apps.json) maps 897
   applications from the source Linux PC to Android equivalents.
2. **Catalog.** [`catalog/mapping.tsv`](catalog/mapping.tsv) has 138
   mapping rules (`play`, `fdroid`, `termux`, `apk`, `search`, `none`).
3. **Device.** [`inventory/dispositivo.json`](inventory/dispositivo.json) stores
   IP, MAC, type and passive-discovery evidence.
4. **Safe plan.** `scripts/auto_install_android.sh --plan` checks storage, API
   level and stores **without installing or opening anything**.
5. **Optional apply.** `--apply` installs Termux packages and opens store pages
   for manual confirmation.
6. **Mirror and release.** Automatic GitHub ⇄ GitLab sync and ZIP release.

## Quick start

```bash
# On the PC
python3 scripts/generar_inventario.py
python3 tools/verify_catalog.py catalog/mapping.tsv

# In Termux on the device
pkg install python git
git clone https://github.com/BENDER35/sc_autoinst_and_50PUS7855_C20.git
cd sc_autoinst_and_50PUS7855_C20
bash scripts/auto_install_android.sh --plan
cat inventory/plan.txt
```

Android does not allow silent installation of user apps without system
permissions. The script never bypasses that restriction.

## License

MIT. See [`LICENSE`](LICENSE).


## Windows (.NET) version

The mirror is also implemented in C#/.NET 10 under `dotnet/MirrorNet`:

```powershell
cd dotnet\MirrorNet
dotnet publish -c Release -r win-x64 --self-contained false
$env:GITLAB_TOKEN = "your-gitlab-token"
.\bin\Release\net10.0\win-x64\publish\MirrorNet.exe --to=gitlab
$env:GH_TOKEN = "your-github-token"
.\bin\Release\net10.0\win-x64\publish\MirrorNet.exe --to=github
```

Target repositories are preconfigured in `mirror.json`; you can also pass `--repo=owner/name.git`.


## Windows usage

- **WSL2 (recommended):** run `wsl --install`, open Ubuntu and use the `.sh` scripts as on Linux.
- **Native PowerShell:** the mirror scripts have `.ps1` versions in `scripts/`:

```powershell
$env:GITLAB_TOKEN = "your-gitlab-token"
.\scripts\mirror-to-gitlab.ps1
$env:GH_TOKEN = "your-github-token"
.\scripts\mirror-to-github.ps1
```

- If the main script is Bash-only, run it from WSL or Git Bash.


## Android usage

- **Termux (recommended):** install Termux from F-Droid, run `pkg update && pkg install git openssh`, then clone the repository with `git clone <url>`.
- **Termux mirror scripts:** available in `scripts/` with the `.termux.sh` suffix:

```bash
export GITLAB_TOKEN="your-gitlab-token"
./scripts/mirror-to-gitlab.termux.sh
export GH_TOKEN="your-github-token"
./scripts/mirror-to-github.termux.sh
```

- The original `.sh` scripts also work in Termux. If a tool needs a desktop environment, use `proot-distro install ubuntu`.
