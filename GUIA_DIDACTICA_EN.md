# Teaching guide — Philips 50PUS7855/12 Android autoinstaller

Companion to [`sc_autoinst_and_50PUS7855_C20`](README.md) for **Philips 50PUS7855/12** (192.168.1.28, Android TV).

## 1. Goal

Learn to move software from a Linux PC to an Android device safely, checking
storage, Android API, CPU architecture and available stores first.

## 2. Pieces

| File | Purpose |
|---|---|
| `scripts/generar_inventario.py` | Inventories the PC and maps to Android. |
| `catalog/mapping.tsv` | 138 mapping rules. |
| `inventory/apps.json` | 897 mapped applications. |
| `inventory/dispositivo.json` | Device network data (68:07:0a:60:a5:fe). |
| `scripts/auto_install_android.sh` | Plan, apply and verify. |
| `tools/verify_catalog.py` | Validates the catalog without installing. |
| `scripts/mirror-to-*` / `.github/workflows/` | GitHub ⇄ GitLab mirror. |

## 3. Safe first run

```bash
python3 tools/verify_catalog.py catalog/mapping.tsv
bash scripts/auto_install_android.sh --plan --report /tmp/plan.txt
cat /tmp/plan.txt
```

`--plan` installs nothing.

## 4. On the device

```bash
pkg install python git
git clone https://github.com/BENDER35/sc_autoinst_and_50PUS7855_C20.git
cd sc_autoinst_and_50PUS7855_C20
bash scripts/auto_install_android.sh --plan
```

`--apply` installs Termux packages and opens store pages. Play/F-Droid apps
always need manual confirmation.

## 5. Device profile

Android TV profile: many phone apps have no TV version; the plan suggests alternatives and needs on-screen confirmation. Evidence: mDNS mt5887.local + servicio _philipstv_rpc._tcp (6_50PUS7855/12) en el puerto 1925.

## 6. What it does NOT do

It never bypasses Android permissions, deletes apps/data, or accesses other
machines on the network.


## Appendix: Windows (.NET) version

1. Install the .NET 10 SDK and open PowerShell in `dotnet/MirrorNet`.
2. Publish with `dotnet publish -c Release -r win-x64 --self-contained false`.
3. Set `GITLAB_TOKEN` or `GH_TOKEN` and run `MirrorNet.exe --to=gitlab` or `--to=github`.
4. The program checks every `git` exit code and reports failures.


## Appendix: Android

1. Install Termux from F-Droid (not Google Play) and run `pkg update && pkg install git openssh`.
2. Clone the repository: `git clone <url> && cd <repo>`.
3. To sync mirrors from your phone, set `GITLAB_TOKEN` or `GH_TOKEN` and run `scripts/mirror-to-gitlab.termux.sh` or `scripts/mirror-to-github.termux.sh`.
4. Verify with `git status`, `git ls-remote` and by checking the changes on the other platform.
