# Passerelle ESPHome Modbus RTU : chaudière Oertli DIEM4 → Home Assistant

Documentation du fichier `oertli-diem4_v3.yaml`, configuration ESPHome qui fait d'un ESP32-S3 (module RS485/CAN Waveshare) une passerelle Modbus RTU entre la régulation Diematic 4 d'une chaudière Oertli / De Dietrich et Home Assistant.


## Sommaire

1. [Présentation](#1-présentation)
2. [Matériel](#2-matériel)
3. [Raccordement à la chaudière](#3-raccordement-à-la-chaudière)
4. [Mise en service ESPHome](#4-mise-en-service-esphome)
5. [Intégration Home Assistant](#5-intégration-home-assistant)
6. [Registres Modbus et codage des modes](#6-registres-modbus-et-codage-des-modes)

---

## 1. Présentation

`oertli-diem4_v3.yaml` est une configuration **ESPHome** qui :

- interroge en Modbus RTU (9600 bauds, 8N1, esclave `0x0A`) la régulation Diematic 4 ;
- expose les températures, pressions, consignes et modes du circuit chauffage, de l'ECS vers Home Assistant par l'API ESPHome (découverte automatique) ;
- fournit deux interrupteurs de pilotage : **ECS - Temporaire** et **Chauffage - Vacances(antigel)**.

---

## 2. Matériel

### 2.1 Carte et paramètres UART / Modbus (tels que dans le YAML)

| Élément | Valeur dans le YAML | Ligne |
|---|---|---|
| Variante MCU | `esp32` / `variant: esp32s3`, framework `esp-idf` | 5-8 |
| Nom du nœud | `oertli-diem4` (nom « friendly » : `Chaudière Oertli DIEM4`) | 2-3 |
| UART (id `mod_bus`) | `tx_pin: GPIO17`, `rx_pin: GPIO18` | 28-31 |
| Vitesse / format | 9600 bauds, 8 bits de données, parité `NONE`, 1 bit de stop | 32-35 |
| Contrôle de sens RS485 | `flow_control_pin: GPIO21` (composant `modbus`, id `modbus_oertli`) | 37-41 |
| Délai entre trames | `send_wait_time: 200ms` | 41 |
| Adresse esclave Diematic | `address: 0x0A` (composant `modbus_controller`, id `oertli`) | 43-48 |
| Intervalle de rafraîchissement | `update_interval: 10s`, `command_throttle: 250ms` | 47-48 |

### 2.2 Module Waveshare

- la carte waveshare ESP32-S3 embarque une interface RS485 et un convertisseur CAN, elle supporte le WIFI/Bluetooth
- ESP32-S3 avec TX `GPIO17`, RX `GPIO18` et un contrôle de direction `GPIO21`.
- Le module Waveshare RS485/CAN visé est **ESP32-S3-RS485-CAN de la marque waveshare**
- Le YAML ne configure aucun bus CAN. Seule la liaison RS485 est utilisée.
<img width="420" height="357" alt="image" src="https://github.com/user-attachments/assets/7292d482-edc3-49bb-986c-e07a5a090f9a" />

---

## 3. Raccordement à la chaudière

> **Avertissement** : couper l'alimentation de la chaudière et de la régulation avant tout câblage. Respecter les consignes de sécurité du constructeur. Ne pas raccorder de tension secteur sur le bus RS485.

### 3.1 introduction

la passerelle doit être « raccordée au bus ModBus de la chaudière » à l'aide d'un connecteur mini-din 4 broches, en mode transparent, 9600 bauds, 8N1 (passerelle RS485 ↔ TCP, cas de l'add-on Python).
<img width="600" height="600" alt="image" src="https://github.com/user-attachments/assets/8380c2ad-3097-4c57-bb0e-f1290337cdae" />
<img width="300" height="300" alt="image" src="https://github.com/user-attachments/assets/23bc3320-6406-45f0-a44e-7086231d8257" />

### 3.2 Correspondance broches du YAML ↔ module

| Signal (rôle) | Broche ESP32-S3 dans le YAML | Côté module RS485 | Remarque |
|---|---|---|---|
| Émission UART | GPIO17 (`tx_pin`) | Entrée driver RS485 TX |
| Réception UART | GPIO18 (`rx_pin`) | Sortie receiver RS485 RX |
| Contrôle sens DE/RE | GPIO21 (`flow_control_pin`) | Entrées RS485 EN |

### 3.3 Bus de la chaudière

| Point | Statut |
|---|---|
| Bornes A+ et B- de la régulation Diematic 4 | dans la notice constructeur ; On doit avoir environ +1v en B- et A+. |
| Liaison vers le module | Relier A du module à A de la régulation, B à B. |
| Polarité A/B | **Point d'attention** : une inversion A/B empêche la communication sans erreur évidente. |
---

## 4. Mise en service ESPHome

### 4.1 Prérequis

- ESPHome installé sur le poste (CLI `esphome`).
- Un fichier `secrets.yaml` à côté du YAML, contenant **les trois clés suivantes** (les valeurs ne sont pas reproduites ici) :

| Clé `!secret` | Utilisée par | Rôle |
|---|---|---|
| `wifi_ssid` | `wifi.ssid` | Nom du réseau Wi-Fi |
| `wifi_password` | `wifi.password` | Mot de passe Wi-Fi |
| `api_key` | `api.encryption.key` | Clé de chiffrement de l'API ESPHome (intégration Home Assistant) |

### 4.2 Commandes

```sh
esphome config oertli-diem4_v3.yaml     # validation de la configuration
esphome compile oertli-diem4_v3.yaml    # compilation du firmware
esphome run oertli-diem4_v3.yaml        # compilation, puis flash (USB ou OTA) et logs
```

### 4.3 Premier flash et mises à jour

1. **Premier flash** : par USB, sur le port du module ESP32-S3 (`esphome run` propose le port série). Le YAML désactive la console série de l'ESP32 (`logger.baud_rate: 0`) : les logs ne sortent donc pas sur le port USB ; ils sont accessibles via `esphome logs` en réseau.
2. **Mises à jour** : OTA via la plateforme `esphome` (`ota: - platform: esphome`). Le bloc `encryption:` de l'OTA est vide dans le YAML ; son comportement (mot de passe requis ou non) est **à vérifier** à la première mise à jour.

---

## 5. Intégration Home Assistant

### 5.1 Découverte

1. Vérifier que l'ESP32 est sur le même réseau que Home Assistant.
2. Home Assistant propose généralement l'appareil **ESPHome** automatiquement (intégration ESPHome, découverte via l'API).
3. Saisir la clé `api_key` (celle de `secrets.yaml`) si HA la demande.
<img width="306" height="867" alt="image" src="https://github.com/user-attachments/assets/80db6de4-a3fe-4c0e-8b3a-6c7d8f784135" />

### 5.2 Capteurs (`sensor`, registres holding)

| Nom dans HA | Registre | Type | Décodage / filtre | Unité |
|---|---|---|---|---|
| PARAM: Loi d'eau - Pente | 655 | S_WORD | × 0,1 puis arrondi 2 décimales | — |
| PARAM: Loi d'eau - Pied de courbe jour | 289 | S_WORD | × 0,1 | °C |
| PARAM: Loi d'eau - Pied de courbe nuit | 290 | S_WORD | × 0,1 puis arrondi 1 décimale | °C |
| PARAM: Consigne Jour | 14 | S_WORD | × 0,1 | °C |
| PARAM: Consigne Nuit | 15 | S_WORD | × 0,1 | °C |
| PARAM: ECS - Consigne ballon jour | 59 | S_WORD | × 0,1 | °C |
| PARAM: ECS - Consigne ballon nuit | 96 | S_WORD | × 0,1 | °C |
| Pression Circuit Chauffage | 456 | S_WORD | × 0,1 | bar |
| Vitesse Ventilateur | 455 | S_WORD | brut | rpm |
| Température Retour Chaudière | 453 | U_WORD | signe-amplitude, 0xFFFF → indisponible, × 0,1 | °C |
| Température extérieure | 7 | U_WORD | signe-amplitude, 0xFFFF → indisponible, × 0,1 | °C |
| Température Corps Chaudière | 75 | U_WORD | signe-amplitude, 0xFFFF → indisponible, × 0,1 | °C |
| Température ECS | 625 | U_WORD | signe-amplitude, 0xFFFF → indisponible, × 0,1 | °C |
| Température calculée | 21 | U_WORD | signe-amplitude, 0xFFFF → indisponible, × 0,1 | °C |
| Température ambiante | 18 | U_WORD | signe-amplitude, 0xFFFF → indisponible, × 0,1 | °C |
| zone A - Mode A brut | 17 | U_WORD | brut, sans conversion | — |
| zone B - Mode B brut | 26 | U_WORD | brut, sans conversion | — |
| zone C - Mode C brut | 38 | U_WORD | brut, sans conversion | — |


« Signe-amplitude » : si le bit 0x8000 est à 1, la valeur est `-(raw & 0x7FFF)`, puis × 0,1.

### 5.3 Capteurs textuels (`text_sensor`, mis à jour par le registre 17)

| Nom dans HA | Source | Valeurs possibles |
|---|---|---|
| Chauffage - Mode | Registre 17, bits zone A (masque 0x002F) | `AUTO`, `TEMPORAIRE JOUR`, `TEMPORAIRE NUIT`, `PERMANENT JOUR`, `PERMANENT NUIT`, `ANTIGEL`, `INCONNU` |
| ECS - dérogation | Registre 17, bits ECS (masque 0x0050) | `AUTO`, `TEMPORAIRE`, `PERMANENT`, `INCONNU` |

Les deux capteurs ont `update_interval: never` : ils ne sont mis à jour que lorsque le registre 17 change (voir § 6).

Le registre 17 lui-même (`ECS - Mode A brut`) est déclaré `internal: true` : il n'apparaît pas dans HA.

### 5.4 Interrupteurs (`switch`)

#### ECS - Temporaire (`id: ecs_temporaire`)

| Élément | Comportement |
|---|---|
| État affiché | ON si `(registre 17 & 0x0050) == 0x0050` (mode TEMPORAIRE). OFF sinon (AUTO ou PERMANENT). |
| Registre écrit | **17** (holding), lecture-modification-écriture. |
| Passer en TEMPORAIRE (ON) | Lire le registre 17, puis écrire `(valeur & 0xFFAF) | 0x0050`. |
| Revenir en AUTO (OFF) | Lire le registre 17, puis écrire `valeur & 0xFFAF` (bits ECS effacés). |
| Garde | Si la lecture est absente ou vaut `0xFFFF`, aucune écriture n'est faite. |
| Feedback | État mis à jour immédiatement, puis resynchronisé au prochain rafraîchissement (≤ 10 s). |

Le masque `0xFFAF` efface les bits ECS (0x50) et conserve les autres bits du registre 17 (zone A, etc.).

#### Chauffage - Vacances(antigel) (`id: zone_a_antigel`)

| Élément | Comportement |
|---|---|
| État affiché | ON si `(registre 17 & 0x002F) == 0x0001` (mode ANTIGEL). |
| Portée | **Global au panneau** : le mode est écrit sur les zones **A (17), B (26) et C (38)** ensemble. |
| Passer en ANTIGEL (ON) | 1. Écrire **0** dans le registre **13** (`NBR JOUR ANTIGEL`). 2. Registre 17 : `(valeur & 0xFFD0) | 0x0001`. 3. Registre 26 : idem. 4. Registre 38 : idem. |
| Revenir en AUTO (OFF) | Registres 17, 26 et 38 : `(valeur & 0xFFD0) | 0x0008` (AUTO zone). Le registre 13 n'est **pas** écrit. |
| Masque `0xFFD0` | Efface les bits de zone A (0x2F, dont 0x20 et 0x0F) ; conserve les bits 0x10 et 0x40, donc **les bits ECS 0x0050** sont préservés. |
| Zone C absente | Si la lecture du registre 38 vaut `0xFFFF`, l'écriture pour ce registre est ignorée. Même garde pour 17 et 26. |
| Feedback | État mis à jour immédiatement sur 17 (ON/OFF), puis resynchronisé (≤ 10 s). |

Les commandes Modbus sont mises en file d'attente (`send_wait_time`) : l'ordre d'envoi est conservé.

### 5.5 Entités non exposées par ce YAML

Ce fichier ne déclare **ni `number`, ni `select`, ni `binary_sensor`**. Les consignes et modes ne sont donc pas modifiables depuis HA, hors des deux interrupteurs ci-dessus.

---

## 6. Registres Modbus et codage des modes

### 6.1 Registres utilisés par le YAML

| Registre | Contenu | Lu | Écrit |
|---|---|---|---|
| 7 | Température extérieure | oui | — |
| 18, 21 | Température ambiante / calculée | oui | — |
| 14 / 15 | Consigne jour / nuit | oui | — |
| 17 | Mode zone A + bits ECS | oui | oui (switches ECS et antigel) |
| 26 | Mode zone B (brut) | oui | oui (switch antigel) |
| 38 | Mode zone C (brut) | oui | oui (switch antigel) |
| 59 / 96 | Consigne ECS jour / nuit | oui | — |
| 75 | Température corps chaudière | oui | — |
| 453 / 455 / 456 | Retour / ventilateur / pression | oui | — |
| 625 | Température ECS | oui | — |
| 655 | Pente de la loi d'eau | oui | — |
| 289 / 290 | Pied de courbe jour / nuit | oui | — |

### 6.2 Codage des modes (YAML, commentaires lignes 299-302 et lambda lignes 337-370)

**Zone A (registre 17, masque 0x002F)**

| Code | Mode affiché |
|---|---|
| `0x08` | AUTO |
| `0x24` | TEMPORAIRE JOUR |
| `0x22` | TEMPORAIRE NUIT |
| `0x04` | PERMANENT JOUR |
| `0x02` | PERMANENT NUIT |
| `0x01` | ANTIGEL |

**ECS (registre 17, masque 0x0050)**

| Code | Mode affiché |
|---|---|
| `0x0000` | AUTO |
| `0x0050` | TEMPORAIRE |
| `0x0010` | PERMANENT |

Le YAML n'a **pas de mode ANTIGEL pour l'ECS** (voir § 7).

### 6.3 Règles de lecture

- Une valeur `0xFFFF` ou non finie sur le registre 17 affiche `INCONNU` dans les deux capteurs textuels.
- Une combinaison de bits non listée affiche `INCONNU`.

---
