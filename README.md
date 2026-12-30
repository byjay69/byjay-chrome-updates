# ByJay Chrome Solo — mises à jour

## Télécharger l'installation

[Dernière installation Windows](https://github.com/byjay69/byjay-chrome-updates/releases/latest/download/ByJay-Chrome-Installation.zip)

Ce lien reste identique pour les futures versions.

## Une seule configuration initiale

1. Extraire tout le paquet dans un dossier permanent.
2. Mettre l'extension ByJay dans le dossier **déjà chargé** dans Chrome, puis cliquer Recharger sur sa carte dans `chrome://extensions`. Garder ce chemin conserve l'identifiant et les réglages. Accepter la nouvelle permission de communication locale si Chrome la demande.
3. Ouvrir **Activer les mises à jour.cmd**. Le runtime Python officiel est inclus ; aucune installation Python ni droit administrateur n'est nécessaire.
4. Sélectionner le dossier `extension` chargé par Chrome et coller l'ID ByJay affiché dans `chrome://extensions`. Cliquer Activer.
5. Ensuite : ouvrir ByJay et cliquer **Mettre à jour ByJay**.

Le bouton récupère les paquets signés de ce dépôt, les vérifie, remplace les fichiers et recharge ByJay. Une recherche native active diffère la mise à jour. Les prochains départs sont suspendus ; après une nouvelle version, refaire le test sans achat puis reprendre le planning. La session EA/Sony dans Chrome n'est pas fermée.

## Protection et limites

- Aucun identifiant, cookie ni donnée de club n'est publié ici.
- Le programme local est enregistré pour l'ID ByJay choisi uniquement, sous l'utilisateur Windows courant.
- Les paquets sont vérifiés par signature Ed25519 et empreinte SHA-256. La clé privée de publication n'est pas distribuée.
- Une sauvegarde de la version précédente est conservée ; un remplacement échoué revient en arrière.
- Les changements de permissions ou du programme local demandent une nouvelle installation explicite.
- Le runtime officiel Python est signé par Python Software Foundation. Ne désactivez pas les protections Windows si un avertissement apparaît.
- Nécessite l'extension officielle FUT Simple Trader et un abonnement compatible. Projet indépendant, non affilié à EA, Sony ou FUT Simple Trader. Aucun profit ni absence de sanction n'est garanti.

## Validation

Le canal HTTPS public et le programme local ont été testés sur un dossier jetable : passage de 0.1.2 à 0.1.4, refus d'une autre origine d'extension et absence de réinstallation au deuxième appel. Aucun enregistrement dans le Chrome de l'utilisateur ni accès à ses cookies n'a été effectué pendant ce test. L'association Chrome ↔ programme local reste à faire lors de l'installation sur le PC destinataire.
