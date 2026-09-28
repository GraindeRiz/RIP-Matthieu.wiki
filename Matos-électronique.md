# Plan d'actions – TFE Panneau d'escalade connecté

## Objectif

Un panneau d'entraînement de 80×80 cm avec un kit de prises imprimées en 3D.
Chaque prise contient une puce NFC à l'arrière, lue par un lecteur encastré dans le trou du mur :
le système sait **quelle prise est vissée où**, dynamiquement.
Une électrode cachée dans la prise détecte **quand le grimpeur la prend**.
Les données sont envoyées en Bluetooth à une appli mobile.

---


<img width="1145" height="1374" alt="ChatGPT Image 28 sept  2026, 08_53_46" src="https://github.com/user-attachments/assets/6032f9ea-61a7-495c-9f4d-80fa86c37286" />


## 1. Matériel

### Prises
Imprimées en 3D (PETG), adaptées pour accueillir :
- un tag NFC au dos (logement Ø 36 mm × 0,5 mm, centré sur le trou)
- une électrode en ruban cuivre, 1–3 mm sous la zone de préhension
- une rondelle M10 noyée pendant l'impression (le cuivre passe dessous)

https://www.printables.com/model/1631375-low-poly-climbing-holds-for-kids-or-beginners
https://www.printables.com/model/912746-climbing-starter-kit
https://www.printables.com/model/204532-climbing-hold-1


Exemples (vérifier que la licence autorise la modification) :
- The Full Send Set (https://www.printables.com/model/701175-the-full-send-set-100-climbing-holds)
- Incuts Small & Mid (https://www.myminifactory.com/object/3d-print-rock-climbing-hold-small-mid-incut-15570)

### Boulons
Prêtés par la salle d'escalade ou achetés.
Toutes les vis de la même longueur → toutes les prises avec la même épaisseur au boulon.
Exemple :
- DIN 912 M10 A2-70 (https://www.dhz-proshop.be/fr/inbusbout-met-cilinderkop-en-volledige-draad-din-912-10x50-inox-a2-70-s8)

### Écrous à griffes
M10, fût court (≤ 11 mm) pour ne pas toucher la fraisure de l'antenne. Quantité : 30.

### Planche (mur)
Multiplex WBP 18 mm, découpé en 80×80 cm (Brico), + une chute pour les tests.
Grille 5×5 = 25 trous.
Fraisures en deux profondeurs autour de chaque trou :
- ~2 mm sous l'antenne (autour du boulon)
- ~5 mm sous les composants du lecteur (décalés sur le côté, loin de l'écrou)

### Microcontrôleur
Raspberry Pi 3 (Bluetooth, SPI, I2C intégrés).

### Lecteur NFC
Identifie quelle prise est vissée à cet emplacement. Un par trou, percé au centre, affleurant.
Exemple :
- RFID-RC522 module 13.56MHz (30 pièces, toutes sur la même annonce)

### Tag NFC
Autocollant rond troué au centre, collé au dos de la prise (carte d'identité de la prise).
Exemple :
- https://store.gototags.com/simple-nfc-inlay-ntag213-35-mm-circle-11-mm-hole/
  (ou équivalent AliExpress « NTAG213 35mm hole », pour éviter les frais d'envoi depuis les USA)

### Ferrite
Feuille anti-métal placée sous chaque lecteur, pour protéger le signal NFC de l'écrou en acier.
Exemple : « NFC ferrite sheet anti metal » (AliExpress)

### Capteur tactile
Détecte quand une main touche une prise, sans contact avec le métal.
Chemin : électrode cuivre → rondelle → vis → écrou → fil → MPR121.
Exemple : CJMCU-MPR121 (3 modules = 36 entrées, + 1 de réserve)

### Décodeurs
Choisissent quel lecteur communique avec le Pi (25 lecteurs, pas assez de broches).
Exemple : 74HC154 DIP-24 (3 pièces)

### Buffers SPI (assurance)
Empêchent deux lecteurs de parler en même temps, utilisés seulement si nécessaire.
Exemple : 74HC125 DIP-14 (8 pièces)

### Alimentation
- Chargeur micro-USB 5 V 3 A (prise EU) pour le Raspberry Pi
- Régulateur LM2596 3,3 V fixe (2 pièces) pour alimenter les lecteurs

### Câblage
Nappe, fils Dupont, connecteurs JST-XH, plaque à souder, cosses à œillet (fixation sur les écrous).

### Appli
React + Capacitor (Android + iPhone), connectée au Pi en Bluetooth (BLE).

---

## 2. Ordre de construction (le test est intégré)

Règle d'or : ne pas toucher au grand panneau avant que les étapes 1 à 3 fonctionnent.

1. **Test NFC** – sur la chute : 1 RC522 percé + ferrite + tag + vis + écrou → la lecture fonctionne ?
   - Plan B : lecteur non percé, placé à côté du boulon sous