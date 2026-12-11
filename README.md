# euc_diag_analysis

Outils d'analyse des fichiers de diagnostic InMotion (roues gyro unicycles, testé sur V9).

Le fichier `log.bin` récupéré via l'app EUCRAW (Wheel Settings › Log DL › Download Log) est un buffer circulaire en flash d'enregistrements de 64 octets. Ces outils le décodent intégralement en local, sans upload.

## Outils

| Fichier | Rôle | Dépendances |
|---|---|---|
| `im_diag.html` | Web app offline monofichier : dépose un `.bin` (ou dump xxd) et obtiens un tableau de bord interactif (zoom/pan sur les graphiques, filtres, event analyzer par capture) | aucune — ouvrir dans un navigateur |
| `report_ods.py` | Génère un classeur ODS multi-feuilles : Synthèse, Sorties, Allumages, Événements, Journal, Types, Graphiques. Exporte aussi les PNG dans `<rapport>_graphiques/` | `pip install odfpy matplotlib` |
| `lk_diag.html` | Web app offline monofichier pour les logs d'événements LeaperKim **page 32** (Lynx OG etc.) : dépose un `.txt` (texte `#N time=… code=… values=[…]` ou dump hex) et obtiens synthèse, sorties, tensions, journal | aucune — ouvrir dans un navigateur |

```bash
python3 report_ods.py diag.bin [rapport.ods]
```

## Deux versions du format InMotion (v2 et v4)

Les enregistrements font 64 octets dans les deux versions ; le u32 d'en-tête vaut **2** (V9 et firmwares antérieurs) ou **4** (génération récente — roue ~187 V). L'en-tête est identique : version, compteur (4-7), horloge RTC packée (8-11), uptime ms (12-15), type (16), paramètres (17-23). La télémétrie (24-63) change :

| Champ | v2 (offset) | v4 (offset) |
|---|---|---|
| Tension pack 1 | 0x18 | 0x3A (u16 cV ; 0x26/0x2A portent alors les T° moteur) |
| Tension pack 2 | 0x3E | 0x3C |
| T° moteur 1/2 | 0x3A/0x3C | 0x26/0x2A (sur les types qui y écrivent des températures) |
| Vitesse / courant / angles | 0x1A-0x2C | **non élucidés** (0x18 ≈ commande/duty, 0x1C/0x1E actifs sur les captures) |
| Tiltback / limite / T° MOSFET / carte / batterie / SOC | 0x2E/0x30/0x32/0x34/0x36/0x38 | idem v2 ✓ |
| Échantillons périodiques | types 82, 101 | types **82, 85, 89, 91** (89 = roulage 10 Hz, cadence vérifiée à 100 ms) |

Décodage v4 validé sur `P6-diagnostic.bin` (8192 entrées, 9,5 mois, 639 allumages, 26 sorties, tensions 164-187 V, tiltback 55 / limite 60 km/h). Les sorties v4 n'ont pas de vitesse décodée : durée, SOC et tensions seulement.

## Format binaire (64 octets/enregistrement)

Tous les entiers sont en little-endian. Un enregistrement commence par `02 00 00 00` (u32 version) ; les slots effacés sont à `0xFF` complets.

| Offset | Taille | Champ |
|---|---|---|
| 0x00 | 4 | Version (= 2, u32 LE) |
| 0x04 | 1 | Compteur 8 bits +1 par échantillon périodique (wrap 256 ; 0 sur les événements ; stall d'écriture flash de 100 ms à chaque wrap) |
| 0x05 | 2 | Temps de fonctionnement cumulé persistant, u16 LE en dixièmes de seconde (+1 par tick de 100 ms, continue entre allumages, wrap 65536 ≈ 1 h 49 min) |
| 0x07 | 1 | Réservé (0xFF) |
| 0x08 | 4 | Horloge RTC packée (u32 LE, voir ci-dessous) |
| 0x0C | 4 | Uptime de la session en ms (u32 LE) |
| 0x10 | 1 | Type d'événement |
| 0x11 | 7 | Paramètres d'événement : constantes par type (codes d'état, quasi toujours 0). Type 3 = (8,1,50), type 4 = (4,7,38), type 5 = (4,1,16), type 17 = (12,2,1,1), types 8 et 76 = 1 en 0x12 |
| 0x18 | 2 | Tension pack 1 (cV) |
| 0x1A | 2 | Courant batterie (0,01 A, signé) |
| 0x1C | 2 | Vitesse (0,01 km/h, signé) |
| 0x1E | 2 | Commande type duty/modulation : ~800 à l'arrêt, ~18500 à 34 km/h, suit aussi le courant instantané (FEM + chute ohmique). Vraisemblablement Vq (tension q) |
| 0x20 | 2 | Miroir négatif de 0x1E/0x22 (corr. −0,94 avec le courant) — vraisemblablement Vd (tension d) |
| 0x20 | 2 | ≈ −4,2 × le champ 0x22 (signé) |
| 0x22 | 2 | Courant de phase/q : pente vs courant batterie variant de 0,19 (0-10 km/h) à 1,30 (30-45 km/h), corr. 0,98 |
| 0x24 | 2 | Courant d (désexcitation) : ≈ 0 sous 20 km/h, de plus en plus négatif avec la vitesse (≈ −7 A à 34 km/h) |
| 0x26 | 2 | Tangage (0,01°, signé) |
| 0x28 | 2 | Consigne de tangage (0,01°, signé) |
| 0x2A | 2 | Roulis (0,01°, signé) |
| 0x2E | 2 | Vitesse de tiltback (0,01 km/h) |
| 0x30 | 2 | Limite de vitesse active, dynamique : 1500/1800/3000/4000 (15/18/30/40 km/h configurés) et valeurs intermédiaires (1931, 1467, 2997) probablement de derating (batterie faible : 29,97 km/h relevé à 14 % de SOC) |
| 0x32 | 2 | T° MOSFET ((raw − 50000)/100) |
| 0x34 | 2 | T° carte ((raw − 50000)/100) |
| 0x36 | 2 | T° batterie (raw/2) |
| 0x38 | 2 | État de charge (%) |
| 0x3A | 2 | T° moteur 1 ((raw − 50000)/100) |
| 0x3C | 2 | T° moteur 2 ((raw − 50000)/100) |
| 0x3E | 2 | Tension pack 2 (cV) |

Valeurs invalides : `0xFFFF` ou hors plage physique → ignorées.

### Horloge RTC packée (offset 0x08)

u32 LE, bits (origine 2020) :

`(année−2020)` bits 0-5 · `mois` bits 6-9 · `jour` bits 10-14 · `heure` bits 15-19 · `minute` bits 20-25 · `seconde` bits 26-31

### Types d'événement

| Type | Signification |
|---|---|
| 1-5 | Boot / mise sous tension (les sessions sont comptées dessus) |
| 6 | Bouton / changement de mode |
| 7 | Début de roulage |
| 82 | Échantillon télémétrie 10 Hz (en roulage) |
| 101 | Échantillon télémétrie (à l'arrêt) |
| 81 / 83 | Début / fin de capture d'événement |
| 35 / 36 | Enregistrements de boot pré-télémétrie : IMU non calibré (tangage == roulis bruts identiques), températures invalides, pack 1 absent sur le type 35 (0x18 = 50). Sur le type 36, 0x30 montre la limite de vitesse montant par paliers de 0,10 km/h (rampe de démarrage) |
| 76 | Première alerte batterie faible : unique occurrence à 12 km/h, SOC 14 %, 68,2 V |
| 11 / 42 | Étapes de derating de la limite de vitesse (alternance) — hypothèse |
| 17 / 18 / 23 | Étapes de re-rating de la limite quand la tension revient — hypothèse |
| 8, 11, 12, 13, 17, 18, 20, 21, 23, 42, 68 | Non élucidés (les types 8 et 42 encadrent souvent des changements de limite de vitesse, mais pas systématiquement) |

### Derating batterie faible (épisode du 2026-07-13, hypothèse)

À SOC 14 % (68 V), la limite de vitesse 0x30 descend par étapes, chaque étape journalisée comme événement : 29,97 (type 76) → 21,40 (11) → 19,31 (42) → 16,12 (11) → 14,67 (42) en ~20 s, puis 12,74 (17) → 14,90 (23) → 15,00 (18) après remontée à SOC 15 %. Le tiltback 0x2E suit légèrement (34,34 → 35,00). Au boot suivant (types 36), la limite remonte par paliers de 0,10 km/h — confirmation que 0x30 est la limite active, pas un réglage statique.

### Commande moteur (0x1E-0x25, hypothèse FOC)

- 0x1E : commande croissant avec la vitesse (~800 à l'arrêt, ~18 500 à 34 km/h) et le courant instantané — vraisemblablement Vq ou l'indice de modulation. Un fit linéaire Vq = a·vitesse + b·Iq ne donne que R² ≈ 0,5, donc l'échelle exacte reste inconnue
- 0x20 : miroir négatif (corr. −0,94 avec le courant) — vraisemblablement Vd
- 0x22 : courant de phase/q, pente vs courant batterie variant de 0,19 (0-10 km/h) à 1,30 (30-45 km/h)
- 0x24 : courant d de désexcitation — ≈ 0 sous 20 km/h, ≈ −7 A à 34 km/h, corrélé à la vitesse même à courant contrôlé



Les types 81/83 encadrent un flux 10 Hz continu. Une « capture » est reconstruite en fusionnant les échantillons périodiques autour d'une rupture du flux (gap > 1,5 s) : échantillons d'avant + d'après, avec l'entrée non-périodique présente dans le gap comme déclencheur. Les captures sans déclencheur correspondent à des coupures d'alimentation ou des arrêts log.

## Logs LeaperKim « page 32 » (Lynx OG, anciens firmwares)

Deuxième génération d'outils : `lk_diag.html` analyse les logs d'événements LeaperKim de l'ancien protocole « page 32 » (loeuc-core : `parseLeaperKimLogPage32Records`). Le format récent « page 33 » (Lynx S, Sherman S…) porte le nom des événements et jusqu'à 8 valeurs 32 bits ; la page 32 n'a **ni nom ni compteur** : 5 octets bruts signés par événement. `lk_diag.html` décode les deux formes de fichier (texte brut ou dump hex).

Chaque ligne du log :
- `#index` : position dans le buffer circulaire (le fichier va du **plus récent au plus ancien**)
- `time` : secondes Unix BE, ou `0.0.0.0` / petit nombre = horloge non réglée (juste après boot, avant synchro app)
- `code` : code d'événement u16
- `values` : 5 octets signés

| Code | Signification |
|---|---|
| 0 | Empreinte roue écrite avant chaque événement : [ID processeur ×2, modèle FW, minor, patch] — constante pour une roue donnée |
| 1 | BtnOff (extinction par bouton). Deux variantes : **résumé** `[0, dist_hi, dist_lo, 0, temp?]` avec distance = `v1<<8 \| (v2&0xFF)` mètres ; **tension** `[0,0,0, V_hi, V_lo]` avec V = u16 BE en centivolts |
| 2 | UnPlugCharger — chargeur débranché ; `v3,v4` = tension au débranchement |
| 40 | Inconnu — `v0` ≈ tension pack (hypothèse) |
| 65535 | Slot de flash effacé (fin de buffer) |

Décodages validés sur le log d'une **Lynx OG** (5 semaines) : 89 sorties, 297,7 km, commute de ~2120 m visible deux fois par jour ; tensions de repos 120–128 V ; distance = `v1<<8 | (v2&0xFF)` m confirmée par la répétition du trajet quotidien. Restent à élucider : `v0` (toujours 0 sur BtnOff), le sens exact de `v4` (-6..+7, probablement température °C) et le code 40.

## Champs non élucidés

- Signification exacte des types mineurs restants (8, 11-13, 17-23, 42, 68)
- Échelle exacte des commandes FOC (0x1E-0x25)
- Valeurs intermédiaires de la limite 0x30 (derating ?)

## Licence

Voir [LICENSE](LICENSE).
