# release/ — firmwares compilés

Binaires **prêts à flasher** du firmware GRBL Mega‑5X personnalisé HotWire4X.
Ce dossier est **versionné** (contrairement à `build/`, qui est un cache jetable ignoré par git).

## Provenance

Ces `.hex` sont **compilés depuis les sources de ce dépôt** (`libraries/grbl/`), via l'IDE
Arduino : **Croquis ▸ Exporter les binaires compilés**, puis copie du fichier obtenu
(`grblUpload/build/arduino.avr.mega/grblUpload.ino.hex`) ici sous un nom parlant.

- **Carte cible :** Arduino Mega 2560 + shield RAMPS 1.4
- **Version firmware :** `1.2i` build `20260701` (`GRBL_VERSION` / `GRBL_VERSION_BUILD` dans `libraries/grbl/grbl.h`)
- **Variante fournie :** `.hex` **sans bootloader** → à flasher via **XLoader** ou **avrdude**
  (le bootloader Mega d'origine est conservé).

## Convention de nommage

```
grbl-Mega5X-HotWire4X-ri_v<version>-<build>.hex
```

Exemple : `grbl-Mega5X-HotWire4X-ri_v1.2i-20260701.hex`

## Publication

Chaque version est aussi publiée en **release GitHub**, sous le nom stable
`grbl-Mega5X-HotWire4X.hex` (sans numéro de version) : l'adresse
`…/releases/latest/download/grbl-Mega5X-HotWire4X.hex`, citée par le site hotwire4x.com,
suit ainsi toujours la dernière version. Le tag de la release reprend `v<version>-<build>`.

## Régénérer / mettre à jour

1. Compiler le croquis `grblUpload` dans l'IDE (carte *Arduino Mega or Mega 2560*, proc. *ATmega2560*).
2. **Croquis ▸ Exporter les binaires compilés**.
3. Copier `grblUpload/build/arduino.avr.mega/grblUpload.ino.hex` ici, renommé selon la convention
   ci‑dessus (mettre à jour `<version>`/`<build>` si `grbl.h` a changé).

> Rappel : à chaque changement de `N_AXIS` ou de disposition EEPROM, faire `$RST=*` après flash.
> Voir `firmware-grbl-mega-5x.md` (§5) pour les réglages `$` à appliquer.

---

## Variante D8 (chauffe sur D8 — machines type RCKeith)

### Qui est concerné

Les tables à fil chaud construites selon le
[guide RCKeith](https://rckeith.co.uk/electronics-build-guide-arduino-mega-2560-ramps-1-4/)
câblent le fil chaud sur la **sortie MOSFET 12 V D8** du RAMPS (le gros bornier à vis,
*« The hot wire is connected to the D8 plug on the board »*), et non sur le signal
Servo 2 (D6) utilisé par défaut par HotWire4X. Pour ces machines **déjà câblées**, une
variante du firmware avec la chauffe sur D8 évite tout recâblage.

> La version **par défaut** du dépôt reste **D6** (`.hex` publié sous le nom stable).
> La variante D8 est un **second binaire**, à produire et publier à part.

### Différence technique D6 → D8

| | Défaut HotWire4X (D6) | Variante RCKeith (D8) |
|---|---|---|
| Broche Mega | D6 (Servo 2) | D8 (bornier MOSFET 12 V) |
| Niveau du signal | 0‑5 V logique (MOSFET/opto **externe** requis) | pilote le **MOSFET embarqué** du RAMPS |
| PWM | 8 bits, 244 Hz | **identique** : 8 bits, 244 Hz |
| Ligne `$I` | `[BOARD:RAMPS 1.4 - HotWire4X PWM-D6 - R.ILTIS]` | `[BOARD:RAMPS 1.4 - HotWire4X PWM-D8 - R.ILTIS]` |

Le bloc `SPINDLE_PWM_ON_D8` de `cpu_map.h` a été réécrit pour produire **exactement le même
signal** que D6 (Timer4 en Fast PWM mode 14, TOP = ICR4 = 255, prescaler 1/256) ; seule la sortie
du timer change (OC4C au lieu de OC4A). Le bloc d'origine fra589 (16 bits, ~1,95 kHz) n'est plus utilisé.
La ligne `[BOARD:]` suit automatiquement la broche compilée (`HOTWIRE4X_PWM_TAG` dans `cpu_map.h`) :
impossible de publier un binaire D8 qui s'annoncerait D6.

Vérifié par compilation (arduino-cli, avr-gcc 7.3.0, core AVR 1.8.8) : le binaire D6 reste
**octet pour octet identique** au `.hex` publié, et le désassemblage D8 ne diffère du D6 que par
le registre de comparaison (OCR4C), le bit d'activation (COM4C1), la broche (PH5) et la chaîne `[BOARD:]`.

### Produire le `.hex` D8

1. Dans [`libraries/grbl/config.h`](../libraries/grbl/config.h), section *Spindle, laser and other PWM output* :
   commenter `#define SPINDLE_PWM_ON_D6` et décommenter `#define SPINDLE_PWM_ON_D8`.
   **Ne rien changer d'autre** (`SEPARATE_SPINDLE_LASER_PIN` et `USE_OUTPUT_PWM` restent désactivés : aucun conflit de broche).
2. Compiler le croquis `grblUpload` dans l'IDE Arduino (carte *Arduino Mega or Mega 2560*, proc. *ATmega2560*).
3. **Croquis ▸ Exporter les binaires compilés**.
4. Copier `grblUpload/build/arduino.avr.mega/grblUpload.ino.hex` ici, nommé avec le suffixe `_D8` :

   ```
   grbl-Mega5X-HotWire4X-ri_v<version>-<build>_D8.hex
   ```

   Exemple : `grbl-Mega5X-HotWire4X-ri_v1.2i-20260701_D8.hex`
5. Contrôle après flash : `$I` doit afficher `[BOARD:RAMPS 1.4 - HotWire4X PWM-D8 - R.ILTIS]`.
   **Remettre `config.h` sur D6** (rétablir le défaut du dépôt) avant de committer les sources.
6. En release GitHub, publier ce binaire comme **asset distinct** sous le nom stable
   `grbl-Mega5X-HotWire4X-D8.hex` (en plus de `grbl-Mega5X-HotWire4X.hex` qui reste la version D6).

> Après le flash, appliquer les réglages `$` habituels et faire `$RST=*` si `N_AXIS`/EEPROM a changé.

### Boutons de commande (identiques à la version D6)

La variante D8 ne change **que la broche de chauffe**. Les entrées de commande restent celles de
HotWire4X (connecteur **AUX‑2**, boutons **normalement ouverts**, convention figée dans le firmware) :

| Bouton | Broche Mega | Rôle |
|---|---|---|
| **STOP** | **A12** + GND | arrête le mouvement et coupe la chauffe (entrée « porte » GRBL détournée ; les moteurs restent sous tension) |
| Pause *(facultatif)* | A10 + GND | suspend le mouvement |
| Reprise *(facultatif)* | A11 + GND | reprend après une Pause |

> **Ne rien brancher sur A9** : c'est l'entrée *Reset*, elle redémarre la carte et la position du fil est perdue.

Les machines type RCKeith n'avaient **aucun bouton matériel** (stop uniquement logiciel, côté PC) :
ces entrées sont donc un ajout appréciable — au minimum un **STOP sur A12**.
Voir `firmware-grbl-mega-5x.md` et la page <https://hotwire4x.com/fr/prerequis/ramps> pour le câblage détaillé.

### ⚠️ Le STOP n'est pas un arrêt d'urgence

Le bouton STOP **ne coupe aucune alimentation** : il arrête le mouvement et la chauffe, mais laisse
les moteurs sous tension. Un vrai **arrêt d'urgence matériel**, coupant l'alimentation des moteurs
**et** de la chauffe, reste indispensable et doit être câblé **indépendamment de l'Arduino**.
Ce point vaut pour la version D6 comme pour la variante D8.
