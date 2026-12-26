# Luciol

![Luciol — une luciole dans la lumière](firefly.webp)

[**Découvrir la musique ↗**](https://lucper01.github.io/Luciol/) · [Espace artiste](https://lucper01.github.io/Luciol/publish.html)

Un espace d'écoute indépendant pour publier et partager les albums, EP et singles de Luciol. La vitrine est responsive, avec un lecteur continu, recherche, pages d’albums partageables, lecture aléatoire et file d’attente.

## Publication

Ouvrir `publish.html` depuis **Espace artiste**. Préparer une sortie : titre, format, date, pochette et fichiers audio. Réordonner et préécouter les titres avant de publier.

Créer un jeton GitHub à permissions fines, limité à ce dépôt, avec **Contents : Read and write** et une durée de validité courte. Le jeton est gardé uniquement en mémoire pendant la session. Une publication crée les fichiers audio, la pochette et la mise à jour de `catalog.json` dans un commit Git unique. Aucun jeton ni fichier non publié n'est enregistré par la page de publication. Ne pas publier de fichiers dont on ne possède pas les droits nécessaires.

- MP3, M4A, AAC, OGG, OPUS, WAV, FLAC et WebM sont acceptés par le formulaire ; la lecture réelle dépend du navigateur.
- Maximum imposé par l'interface : 25 Mo par titre, 6 Mo pour la pochette, 150 Mo de nouveaux fichiers par publication. Les formats compressés sont recommandés.
- Le retrait d'une sortie la masque dans le catalogue mais ne supprime pas ses fichiers publics de l'historique Git.
- GitHub Pages impose des limites de taille et de bande passante ; pour une discographie importante ou une audience élevée, déplacer le stockage des médias vers un hébergement adapté.
- Le site public doit être servi depuis GitHub Pages (branche `main`, dossier racine). Le déploiement peut prendre quelques minutes après chaque publication.

Les données locales du Studio V1.1 n'ont pas été migrées ni effacées ; cette version reste accessible dans `studio-archive.html` depuis l'espace artiste. 

## Développement

Servir ce dossier avec un serveur HTTP local, par exemple `python3 -m http.server 8000`. La page publique charge `catalog.json` et les médias relatifs dans `music/`. Aucun compte visiteur, analyse d’audience ni bibliothèque JavaScript externe n'est nécessaire.

