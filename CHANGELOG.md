# Historique des versions

## 1.3.0 — 2026-12-12 — Mise à jour automatique

**Français**

- Mise à jour automatique signée : recherche 10 s après le lancement puis toutes les 24 h (même fenêtre fermée), bandeau « Version X disponible » avec les nouveautés, « Installer » / « Plus tard », réglage « Rechercher les mises à jour automatiquement » et bouton « Rechercher maintenant ». L'installateur est téléchargé **dans le dossier protégé** de l'installation (`update`, DACL administrateurs), sa signature minisign (clé publique intégrée, liée au nom du fichier et à la version) est vérifiée sur ce fichier, puis ce même fichier est lancé en silencieux (`--quiet --relance`) ; rJb se ferme, est remplacé en gardant réglages et profils, et se relance. Sans droits administrateur, « Installer » relance rJb en administrateur (invite UAC). Une copie portable ou un dossier non protégé n'est jamais mis à jour automatiquement : lien vers la version. Seule connexion ajoutée : GitHub.
- La publication d'une version signe l'installateur en CI (`rJb-Setup.exe.sig`).
- Dernière installation manuelle : cette version est la première à contenir la mise à jour automatique.

### English

- Signed automatic updates: check 10 s after launch then every 24 h (even with the window closed), a "Version X available" banner with release notes, "Install" / "Later", a "Check for updates automatically" setting and a "Check now" button. The installer is downloaded **into the protected install folder** (`update`, administrators-only DACL), its minisign signature (embedded public key, bound to the file name and version) is verified on that file, then that same file is run silently (`--quiet --relance`); rJb closes, is replaced keeping settings and profiles, and restarts. Without administrator rights, "Install" restarts rJb elevated (UAC prompt). A portable copy or unprotected folder is never updated automatically: a link to the release is shown. The only added connection is GitHub.
- Publishing a release now signs the installer in CI (`rJb-Setup.exe.sig`).
- Last manual install: this is the first version containing automatic updates.

## 1.2.4 — 2026-12-11 — Sécurité / Security

- `serde_json` 1.0.157 : corrige RUSTSEC-2026-0649, RUSTSEC-2026-0650 et RUSTSEC-2026-0659 (lecture de JSON non fiable). `serde` 1.0.230 (la 1.0.229 a été retirée). Aucune nouvelle fonctionnalité.
- `serde_json` 1.0.157: fixes RUSTSEC-2026-0649, RUSTSEC-2026-0650 and RUSTSEC-2026-0659 (untrusted JSON parsing). `serde` 1.0.230 (1.0.229 was yanked). No new features.

## 1.2.3 — 2026-12-03 — Maintenance

- Mise à jour des dépendances : `tray-icon` 0.28, `eframe` 0.38, `windows-sys` 0.101, `winres` remplacé par `winresource`, verrou `Cargo.lock` actualisé (PR #10). Aucune nouvelle fonctionnalité.
- Dependency maintenance: `tray-icon` 0.28, `eframe` 0.38, `windows-sys` 0.101, `winres` replaced by `winresource`, refreshed `Cargo.lock` (PR #10). No new features.

## 1.2.2 — 2026-11-08 — Sécurité / Security

- Les chemins des exécutables système et le dossier Windows sont résolus par les API Windows, sans dépendre de `SystemRoot` transmis au processus.
- System executables and the Windows directory are resolved through Windows APIs instead of trusting the process's inherited `SystemRoot`.
- `winget` est résolu dans le paquet App Installer protégé, sans interpréteur de commandes ni recherche par `PATH`; la suppression différée utilise des littéraux PowerShell échappés.
- Resolve `winget` inside the protected App Installer package without a command interpreter or `PATH` search; deferred self-removal uses escaped PowerShell literals.
- Ajout de contrôles ciblés pour les chemins système, la sélection du paquet App Installer et l'échappement des chemins de désinstallation. Les vidages HID sont limités à 64 rapports.
- Add focused checks for system paths, App Installer package selection and uninstall-path escaping. HID response draining is capped at 64 reports.

## 1.2.1 — 2026-11-07 — Sécurité / Security

- Création atomique des dossiers avec propriétaire/DACL protégés dès l'origine ; refus d'une création concurrente non fiable. Migration par défaut vers un emplacement protégé, sans suivre les anciens dossiers non fiables ; rJb désactive l'ancien démarrage élevé avant migration.
- Create directories atomically with protected ownership/DACLs; reject an untrusted concurrent creator. Default upgrades choose a protected location and do not traverse unsafe old folders; rJb disables unsafe previous elevated startup before migration.
- Vérification des pointeurs COM avant utilisation ; Tokio 1.54.1 dans le verrou de dépendances. Éditeur documenté dans EDITEUR.md.
- Check COM output pointers before use; update Tokio lock entry to 1.54.1.
**Français**

- Installation : chemins ambigus et jonctions refusés ; résolution des chemins, contrôle des propriétaires et droits réels des dossiers et de leurs parents.
- Échec explicite si la protection ne peut pas être établie. Exécutables protégés et vérifiés avant remplacement.
- Le démarrage à privilèges élevés exige une installation dont les droits réels sont vérifiés.
- CI : Actions épinglées, publication isolée et tests Windows des ACL/jonctions.

**English**

- Reject ambiguous paths and reparse points, resolve paths, and verify actual owners and directory/parent permissions.
- Fail closed on protection errors; protect staged executables before replacement.
- Elevated autostart requires a verified protected installation.
- Pin CI Actions, isolate release permissions and add native ACL/junction tests.


## 1.2.0 — 2026-11-06

**English**

- **8 languages**: English, French, Spanish, German, Italian, Portuguese, Chinese and Japanese. Your Windows language is picked automatically; *Settings › Language* lets you switch, instantly (no restart, notification area menu included).
- The installer also uses the chosen language.
- Chinese and Japanese: the matching Windows font (Microsoft YaHei, Yu Gothic…) is loaded only for those languages.

**Français**

- **8 langues** : français, anglais, espagnol, allemand, italien, portugais, chinois et japonais. La langue de Windows est choisie automatiquement ; *Réglages › Langue* permet d'en changer, immédiatement (sans relancer, menu de la zone de notification compris).
- L'installateur utilise lui aussi la langue choisie.
- Chinois et japonais : la police de Windows correspondante (Microsoft YaHei, Yu Gothic…) est chargée seulement pour ces langues.

## 1.1.0 — 2026-11-05 — Publication open source

- Code publié sous licence GNU GPL v2 ou ultérieure (protocoles issus d'OpenRGB).
- **Installateur** : la version déjà installée est indiquée et remplacée proprement (fichiers de l'ancienne version retirés, inscription Windows réécrite) ; profils et réglages conservés.
- Crédit « jeremdevgit » dans l'application, l'installateur, *Paramètres › Applications* et les propriétés du fichier ; mention des licences OpenRGB et PawnIO dans « À propos ».
- Réglages : nouvelle section **Mes autres logiciels** (liens ouverts sans droits administrateur).
- Versions construites par GitHub Actions, avec contrôle automatique du binaire.

## 1.0.1

- Première version publique : effets synchronisés sur les périphériques USB, la mémoire, la carte mère et la carte graphique ; installateur intégré.
