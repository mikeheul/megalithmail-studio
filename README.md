# MegalithMail Studio

Serveur de mail **de test** pour développer et enseigner : il intercepte les mails
envoyés par un site en développement (formulaire de contact, confirmation de
commande, mot de passe oublié…) et les affiche dans une boîte de réception claire.
**Aucun mail n'est réellement envoyé.**

> Version **0.1.1** · Windows 64 bits (installateur ou archive ZIP)
> Gratuit pour l'apprentissage, l'enseignement et le développement local —
> voir [LICENCE.md](LICENCE.md)

## Ce que fait l'application

- Un faux serveur SMTP sur `127.0.0.1`, port **1025** (modifiable).
- Une boîte de réception : liste, recherche, filtres (non lus, pièces jointes),
  rangement par domaine de l'expéditeur.
- Pour chaque mail : **aperçu** (bureau, tablette, mobile), **texte**,
  **en-têtes**, **source** brute, **pièces jointes** enregistrables, export `.eml`.
- Un onglet **Contrôles** pédagogique : objet, version texte absente, liens vers
  `localhost`, images distantes ou sans texte alternatif, poids du message.
- Les images distantes sont **bloquées** dans l'aperçu tant que vous ne cliquez
  pas sur « Afficher » ; les liens et les scripts sont désactivés.
- Notification Windows à chaque nouveau mail, démarrage avec Windows et
  réduction dans la zone de notification (en option).
- Bouton **Envoyer un mail de test** pour montrer l'outil sans rien configurer.

## Connecter votre site

| Réglage | Valeur |
|---|---|
| Serveur | `127.0.0.1` |
| Port | `1025` |
| Authentification | aucune |
| Chiffrement | aucun |

Le bouton **Comment connecter mon site ?** affiche le code prêt à copier pour
`php.ini` (fonction `mail()`), PHPMailer, Laravel et Symfony.

Avec **MonolithStack Studio**, le fichier à modifier est
`C:\MonolithStack\conf\php.ini`. Redémarrez Apache après le changement.

## Où sont les mails ?

Dans `C:\MegalithMail\mails` : un fichier `.eml` (ouvrable dans Outlook ou
Thunderbird) et un fichier `.json` par message. Les réglages sont dans
`C:\MegalithMail\settings.json`. La variable d'environnement
`MEGALITHMAIL_HOME` change ce dossier. Par défaut, les mails sont conservés
7 jours.

## Construire l'application

Prérequis : Node.js 20 ou plus récent.

```
npm install
npm start        # lancer en mode développement
npm run dist     # installateur + ZIP dans dist/ (à lancer sous Windows)
```

L'installateur est unique : `MegalithMail-Studio-Setup-<version>.exe`.
L'application n'est pas signée numériquement : Windows peut afficher
*« Windows a protégé votre ordinateur »* au premier lancement
(**Informations complémentaires** puis **Exécuter quand même**).

## Tests

```
node tests/core.test.js                                   # serveur SMTP, stockage, réglages
xvfb-run -a npx electron --no-sandbox tests/harness.js    # interface réelle (Linux)
```

Le second test lance l'application, envoie de vrais mails au serveur SMTP et
vérifie l'interface ; il écrit des captures dans `/tmp/mmshots`.

## Limites

- Pas de chiffrement (STARTTLS) ni d'authentification : l'outil est fait pour un
  usage local uniquement.
- Taille maximale d'un message : 30 Mo.
- Version 0.1.1 testée sous Linux ; l'installateur Windows, les notifications
  natives et le démarrage avec Windows restent à valider sur un poste Windows.

© 2026 Mickaël MURMANN
