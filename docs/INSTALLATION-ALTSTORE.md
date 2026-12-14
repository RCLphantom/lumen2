# Installer LUMEN avec AltStore (gratuit, sans Sideloadly)

AltStore est un outil officiel et gratuit, qui signe l'app avec TON Apple ID.
Le serveur (AltServer) tourne sur ton PC Windows et réinstalle l'app automatiquement chaque semaine.

## Ce qu'il faut

- Un PC Windows, un iPhone (iOS 16 ou plus récent) et un câble USB.
- **iTunes** et **iCloud pour Windows**, téléchargés depuis apple.com (pas depuis le Microsoft Store).
- Un Apple ID gratuit. Conseil : utilise-en un dédié à LUMEN, pas ton compte principal.
- Le PC et l'iPhone sur le même Wi-Fi.
- Le fichier `Lumen-unsigned.ipa` (téléchargé depuis l'onglet Actions de ton dépôt GitHub, artefact « Lumen-unsigned-ipa »).

## 1. Installer AltServer sur le PC

1. Va sur **altstore.io** (seul site à utiliser) et télécharge **AltServer pour Windows**.
2. Installe-le et lance-le : une icône apparaît dans la zone de notification (près de l'horloge).

## 2. Préparer l'iPhone

1. Branche l'iPhone en USB, accepte « Faire confiance à cet ordinateur ».
2. **Réglages > Confidentialité et sécurité > Mode développeur** : active-le puis redémarre.
   AltStore en a besoin sur iOS 16 et plus. C'est le seul réglage de ce type nécessaire.
3. Dans iTunes, coche **Synchroniser via le Wi-Fi** pour cet iPhone.

## 3. Installer AltStore sur l'iPhone

1. Clic sur l'icône AltServer > **Install AltStore** > ton iPhone.
2. Entre ton Apple ID et ton mot de passe. AltServer les utilise uniquement pour signer, rien n'est envoyé ailleurs.
3. Sur l'iPhone : **Réglages > Général > VPN et gestion de l'appareil** > ton Apple ID > **Faire confiance**.
4. Ouvre AltStore sur l'iPhone.

## 4. Installer LUMEN

Méthode la plus simple : depuis le PC.

1. Dézippe `Lumen-unsigned-ipa.zip` et garde `Lumen-unsigned.ipa` sous la main.
2. Clic sur l'icône AltServer > **Sideload .ipa** > choisis le fichier > ton iPhone.
3. Attends la fin de l'installation. LUMEN apparaît sur l'écran d'accueil.
4. Accepte les accès caméra, micro et photos.

## 5. Renouvellement automatique

- L'installation gratuite dure **7 jours**.
- AltStore la renouvelle tout seul quand AltServer tourne sur le PC et que l'iPhone est sur le même Wi-Fi.
- Si l'app expire : relance AltServer, ouvre AltStore sur l'iPhone, l'app se rafraîchit.

## Limites à connaître

- **3 apps maximum** actives en même temps avec un Apple ID gratuit (AltStore en compte 3 au total).
- **10 identifiants d'app** nouveaux par semaine : ne change pas l'identifiant à chaque build.
- L'identifiant de LUMEN (`com.lumen.personal.camera` dans `project.yml`) doit être unique. S'il est refusé
  (« identifier already in use »), change-le en `com.tonprenom.lumen`, recommite, puis relance le build.
- Les procédures évoluent avec les versions : en cas de doute, suis les instructions officielles sur altstore.io.

## En cas de problème

- AltServer ne voit pas l'iPhone : vérifie le câble, iTunes et iCloud pour Windows, et le Wi-Fi.
- « Unable to verify app » : vérifie le paramètre « Faire confiance » de l'étape 3.
- Build GitHub rouge : envoie le fichier `build.log` (artefact « logs ») à Claude.
