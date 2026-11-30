## 0.4.11

- Licence d’utilisation dédiée aux éléments originaux de BingOne.
- Avis des composants tiers et licence de la police fournis avec le logiciel.

## 0.4.10

- Installation Windows x64 hors ligne avec assistant, raccourcis et désinstallation.
- La lecture commence au bon repère et conserve la pause lors des changements d’épisode.
- Le diagnostic local vérifie également Chromaprint.
- Les erreurs de lecture des résultats d’un moteur interrompent l’opération sans bloquer les autres flux.

## 0.4.9

- Accueil recentré sur la reprise, avec progression visible et cartes empilées en fenêtre étroite.
- Validation des génériques par épisode, avec les états « Non détecté » et « Non analysé ».
- Options avancées repliées dans l’analyse et l’export, et progression des opérations mieux visible.
- Commandes de lecture harmonisées et bouton « Annuler le saut » pendant sept secondes.

## 0.4.8

- Maximisation sans limites de taille fixées à l’ouverture.
- Retour à la fenêtre maximisée après le plein écran si elle était maximisée avant.
- Identité Windows stable pour la barre des tâches et notification ciblée de mise à jour de l’exécutable.
- Icône B multi-résolution embarquée et fichier ICO versionné pour les raccourcis.

## 0.4.7

- Barre de lecture et sauts sur la durée de la séance complète.
- Gestion des projets et sessions : duplication et suppression.
- Amélioration de l’accord entre candidats audio et bilan de détection.
- Guide professionnel en français, arabe standard et anglais.
- Logo B et signature by Adil en Cormorant Garamond Italic.

## 0.4.6

- Logo remplacé par le fichier approuvé par Adil : deux maillons vert et doré.
- Même visuel dans l’accueil, le démarrage et l’icône Windows.

## 0.4.5

- Nouveau logo vert émeraude et champagne, cadre en verre avec fond extérieur transparent.
- Icône Windows multi-résolution et signature de démarrage actualisées.
- Nom BingOne en dégradé vert–champagne, avec by Adil à côté.

# 0.4.4

- Accueil illustré, projets récents et session rapide indépendante.
- Import par glisser-déposer, file d’épisodes, repères par épisode et propositions audio groupées en openings et endings.
- Choix de séance entre lecteur et export MP4. Réglages et visite guidée adaptés au nouveau parcours.
- Dégradé turquoise–pêche animé au mouvement du pointeur. Mouvement désactivable et suspendu dans le lecteur.

# 0.4.3

- Nouvelle identité BingOne by Adil.
- Réglages personnels persistants et visite animée en quatre étapes.

# v0.4.2 — Projets anime et progression

- Projets locaux distincts avec nom, total anime/saison fourni par l’utilisateur, liste des déjà vus, barre et pourcentage de progression indépendants des fichiers importés ; création, édition et bibliothèque Mes projets.
- Association explicite de chaque fichier à un numéro de l’anime, suggestions depuis EP001/S01E01, numérotation séquentielle réglable, contrôle des doublons et numéro 0 non comptabilisé. L’ordre de lecture reste réglable séparément ; sélection et reprise sont conservées au réordonnancement.
- Progression manuelle par plages (1-24, 27…) et action Vu / Non vu sur la sélection ; historique conservé même après retrait de fichiers.
- Suivi automatique des portions observées en lecture normale, cumul entre reprises et déduplication. Statut vu seulement à EOF avec au moins 90 % des passages conservés observés ; aperçus, exports, seeks directs et pauses ne suffisent pas. Correction manuelle toujours disponible.
- Reprise par projet et numéro stable, continuation au premier épisode non vu sans point en cours, indication des associations ou fichiers manquants ; lecture de la sélection ou de toute la liste toujours possible.
- Sauvegardes atomiques sérialisées, résumés compacts pour la bibliothèque et récupération des résumés interrompus. Import des anciennes sessions sans supposer leur total ; copie de récupération de l’ancienne dernière session. Format .bingone v2 pour les nouvelles copies.
- Guides et tests de parcours ajoutés. Moteurs, détection affinée 0.3.1, flou et exports conservés. Aucune recherche d’anime en ligne et aucune copie des vidéos dans les projets.

# v0.3.1

- Détection en deux passes : empreintes pour trouver le passage commun, puis corrélation du son mono décodé à 8 kHz pour affiner ses limites. Alignement sur plusieurs extraits intérieurs, tolérance au gain/polarité et à une perturbation locale ; recherche des transitions à pas de 40 ms, sans marge contextuelle fixe ajoutée aux limites affinées.
- Affinage retenu seulement si au moins deux autres épisodes concordent sur les deux limites (écart maximal de 0,45 s dans le groupe). Sinon, proposition estimée conservée et signalée comme telle. Les propositions restent à vérifier et à approuver explicitement.
- Boutons −1 / −0,5 / +0,5 / +1 seconde pour le début et la fin dans les propositions. Ajustements hors de la vidéo ou inversant les limites refusés.
- Audio temporaire limité aux passages candidats, extraction séquentielle par côté, annulation et nettoyage ; aucune vidéo décodée pour l’analyse, aucun nouvel outil natif, cache des empreintes v0.3 réutilisé.
- Tests avec limites connues, décalages fractionnaires, fondus, gain, polarité, bruit indépendant et compression AAC ; résultats détaillés et limites du benchmark dans docs/VALIDATION.md. Les coupes de l’export Rapide restent contraintes par les images clés ; choisir Précis pour les coupes aux images vidéo.

# v0.3.0

- Détection audio expérimentale des openings/endings par empreintes Chromaprint entre 3 à 12 épisodes ; besoin d’au moins trois épisodes correspondants, sans supposer une durée exacte de 90 secondes.
- Recherche limitée au début et à la fin, empreintes compactes, extraction mono séquentielle, cache par identité du fichier et annulation. Aucun envoi audio externe.
- Propositions avec plage temporelle, similarité et nombre d’épisodes communs ; rien n’est appliqué automatiquement. Vérification floutée, modification des horaires, ajout explicite des cases cochées, conservation des repères existants.
- Moteur fpcalc Windows x64 1.6.2 officiel inclus, archive et SHA-256 épinglés, licences conservées.
- Guides français/darija et tests d’intégration audio/validation de l’interface ajoutés. Le plein écran, le flou vérifié et les exports des versions précédentes sont conservés.

# v0.2.2

- Prévisualisation floutée : impose le décodage logiciel pendant le filtre, puis restaure auto-safe pour la vidéo normale. Renforce le flou, rafraîchit l’image même en pause et vérifie vf actif, la largeur de sortie filtrée à 256 px et hwdec-current avant de montrer l’aperçu.
- Le chargement d’un nouvel épisode garde la fenêtre native cachée jusqu’à confirmation du nouveau rendu. En cas d’échec : image cachée, indication d’erreur et rapport d’aperçu accessible.
- Rapport local borné à environ 128 Ko : %APPDATA%/BingOne/preview-diagnostic.txt (version du moteur, filtres, paramètres de sortie, erreurs). Version de BingOne visible en haut et dans le titre pour vérifier le patch installé.
- Le rapport utilisateur de v0.2.1 (son coupé, image claire) n’identifie pas à lui seul la cause matérielle ; la compatibilité GPU est une piste contournée par la nouvelle prévisualisation et le contrôle du rendu permet d’observer tout échec restant.

# v0.2.1

- Plein écran : retire les limites Min/Max héritées de WorkingArea avant l’entrée en FullScreen, puis les restaure à la sortie. Corrige la barre des tâches visible et la marge à droite signalées sur Windows.
- Sans spoiler : aperçu vidéo réellement flouté par mpv (réduction à 256 px puis flou gaussien), à la place du panneau noir permanent. Le son reste coupé, les sous-titres séparés cachés. Afficher sans flou restaure le rendu normal et le son. Naviguer réapplique le filtre. Un panneau provisoire couvre la transition ou l’échec d’application du filtre.
- Aucun changement des vidéos sources ni du rendu exporté : le filtre concerne uniquement le lecteur.
- L’analyse automatique des génériques par comparaison audio est une piste future, non incluse dans ce patch.

# v0.2.0

- Guide : bouton Fermer et touche Échap.
- Repères : mode Sans spoiler activé par défaut, image masquée et son coupé, révélation volontaire, remasquage avant toute navigation temporelle.
- Plein écran accessible aussi dans Regarder/exporter. Commandes et curseur cachés après cinq secondes d’inactivité pendant la lecture ; retour au mouvement de souris ou clavier. Commandes conservées en pause et pendant la manipulation de la timeline.
- Export rapide facultatif sans réencodage, limité aux sources H.264/HEVC avec audio AAC ou sans audio, mêmes paramètres, sans pistes de sous-titres séparées. Coupes approximatives aux images clés, pas de redimensionnement ni chapitres. Refus explicite des sources incompatibles. Export précis conservé.
- Correction Windows supportedOS du premier patch conservée.

# v0.1 · Correctif de démarrage Windows — 2026-11-05

Le rapport utilisateur confirmait `Unable to create child window for native control host` dès la création de la fenêtre principale. Ajout d’un manifeste Windows embarqué déclarant Windows 10/11, requis pour les fenêtres enfants avec composition utilisées par Avalonia NativeControlHost. Le projet référence explicitement ce manifeste pour les prochaines compilations. Les erreurs de démarrage affichent désormais un message et enregistrent un rapport au lieu de fermer silencieusement.

Le correctif cible cette panne identifiée ; le lancement natif sur le PC utilisateur doit encore être confirmé.

# v0.1.0

Première version de BingOne by Adil : import MP4/MKV, ordre naturel, repères et chapitres, copie des horaires, lecture continue avec sauts configurables, export MP4, sauvegarde/reprise, guides français/darija et diagnostic local.
