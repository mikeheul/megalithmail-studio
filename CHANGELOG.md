# Changelog

## 0.1.1 — affichage adaptatif

- Menu **Affichage** (barre du haut) : disposition **3 colonnes**, **liste au-dessus
  du lecteur** ou **lecteur seul** (bouton « Liste », touches J / K) ; menu de gauche
  auto, déplié ou réduit à des icônes ; zoom du texte 100 / 125 / 150 % ; mode
  présentation (menu et notifications masqués, texte agrandi, Échap pour quitter) ;
  position des notifications. Les réglages sont mémorisés.
- Sous 1100 px utiles : menu réduit à des icônes, boutons du lecteur et de la barre
  du haut en icônes (libellé au survol), titre du mail limité à 2 lignes.
- Sous 900 px utiles (zoom élevé), la disposition 3 colonnes passe automatiquement en
  liste au-dessus du lecteur.
- Poignée entre la liste et le lecteur : glisser pour redimensionner, double-clic pour
  revenir à la taille d'origine.
- Notifications en haut à droite par défaut (elles ne masquent plus la fin du mail),
  deux au maximum à l'écran.

## 0.1.0 — première version

- Serveur SMTP de test sur `127.0.0.1` (port 1025 par défaut, modifiable), sans
  authentification ni chiffrement ; messages jusqu'à 30 Mo.
- Boîte de réception : liste, recherche, filtres, rangement par domaine,
  compteurs de non lus, suppression, vidage de la boîte.
- Lecteur : aperçu bureau / tablette / mobile, texte, en-têtes, source brute,
  pièces jointes, export `.eml`. Images intégrées (`cid:`) affichées ; images
  distantes bloquées par défaut ; liens et scripts désactivés.
- Onglet **Contrôles** pédagogique (objet, version texte, liens `localhost`,
  images, poids, copie cachée).
- Aide de connexion avec code prêt à copier : `php.ini`, PHPMailer, Laravel,
  Symfony.
- Réglages : port, durée de conservation (1, 7, 30 jours ou illimitée),
  démarrage avec Windows, notifications, conservation au redémarrage, réduction
  dans la zone de notification.
- Bouton « Envoyer un mail de test » (commande, mot de passe oublié, formulaire
  de contact).
- Thème sombre et clair ; raccourcis `J` / `K` / `Suppr`.
