⚡ Luna

Observe. Comprends. Raisonne.

Un assistant visuel local, léger et accessible.


Luna 🌜est un assistant qui comprend les images : tu lui montres une photo (ou ta webcam) et tu lui poses des questions en français.

Tout fonctionne sur ton ordinateur. Tes images ne sont envoyées nulle part et Internet n'est pas nécessaire pour l'utiliser (voir « Premier lancement »).

Ce qu'il te faut
	
Système	Windows 10 ou 11 (64 bits)
Navigateur	Google Chrome ou Microsoft Edge, version récente
Carte graphique	Une carte compatible WebGPU (la plupart des PC récents, avec carte graphique intégrée ou dédiée)
Mémoire	8 Go de RAM recommandés
Espace disque	Environ 3 Go libres

Luna ne fonctionne pas sur téléphone ni sur tablette, et pas sur Firefox ni Safari.

Installation (une seule fois)
Décompresse le dossier Luna où tu veux (par exemple sur le Bureau). Ne lance pas le programme depuis l'intérieur du fichier .zip.
Ouvre le dossier et double-clique sur main.bat.
Une fenêtre noire s'ouvre. Laisse-la faire :
Si Node.js n'est pas installé sur ton PC, Windows te demande l'autorisation d'installer. Clique sur Oui et suis l'installation (les options par défaut conviennent).
Si c'est la première fois, le programme prépare les composants nécessaires. Cette étape demande une connexion Internet et peut durer quelques minutes.
Quand tout est prêt, ton navigateur s'ouvre tout seul sur Luna.
Utilisation
1. Charger le modèle

En haut à gauche, choisis une quantification puis clique sur Load :

FP16 (≈ 1 Go) : le choix conseillé, plus léger et plus rapide.


Attends que le message « Modèle prêt » apparaisse. Le premier chargement peut prendre quelques minutes.

2. Discuter avec une image (onglet Chat)
Ajoute une image : bouton Choisir une image, glisser-déposer, ou copier-coller. Tu peux aussi utiliser la Caméra.
Écris ta question, par exemple : « Que vois-tu sur cette image ? »
Appuie sur Entrée (ou Envoyer). La réponse s'écrit en direct. Le bouton devient Stop pour l'interrompre.
Nouveau chat efface la conversation.
3. Décrire la caméra en direct (onglet Live caméra)
Clique sur Démarrer le live et autorise la caméra si le navigateur le demande.
Luna décrit ce que voit la caméra, en boucle. Tu peux changer la consigne dans « Prompt du mode live ».
Clique sur Arrêter le live pour finir.
Réglages
Taille image : plus petite = plus rapide, plus grande = plus de détails.
Tokens max : longueur maximale des réponses.
Arrêter Luna

Ferme la fenêtre noire (ou appuie sur Ctrl + C dedans). Tant qu'elle est ouverte, Luna fonctionne. Pour relancer, double-clique de nouveau sur main.bat.

Si ça ne marche pas
Problème	                                                 Solution
« Installation échouée ou annulée »	               Relance main.bat et clique sur Oui quand Windows demande l'autorisation.
« Node.js introuvable après installation »	       Ferme la fenêtre, puis relance main.bat. Si ça persiste, redémarre l'ordinateur.
Le navigateur ne s'ouvre pas	                       Ouvre Chrome ou Edge et va à l'adresse http://localhost:3000
La page ne s'affiche pas / erreur de connexion	       Vérifie que la fenêtre noire est toujours ouverte. Si elle indique un autre port que 3000, utilise celui-là.
« WebGPU : indisponible »                              (en haut de la page)	Utilise Chrome ou Edge à jour. Mets aussi à jour le pilote de ta carte graphique.
Clique sur Envoyer, mais « Clique d'abord sur Load »	Clique sur Load et attends « Modèle prêt ».
Erreur rouge sous le bouton Load	               Redémarre Luna, puis relance Load. Si ça recommence, note le message affiché et envoie-le à la personne qui t'a donné Luna.
La caméra ne démarre pas	                       Autorise la caméra dans la barre d'adresse du navigateur. Vérifie qu'aucun autre programme ne l'utilise.
Réponses très lentes	Choisis FP16, réduis la taille image (256 ou 384), ferme les autres programmes lourds.
Page blanche après une mise à jour	Recharge avec Ctrl + Maj + R.
Pour les curieux : contenu du dossier
Luna/
├── main.bat            ← le fichier à double-cliquer
├── index.html          ← l'interface
├── config.js           ← liste des modèles et chemins
├── infer.js, vl-model.js, vl-processor.js, webgpu-inference.js   
├── package.json        ← liste des composants nécessaires
├── node/               ← installateur de Node.js (utilisé au besoin)
└── public/models/      ← les fichiers du modèle 


Confidentialité

Les images, la caméra et les questions restent sur ton ordinateur. Luna ne les envoie à aucun serveur.

Licence et crédits

# Luna By Sanogo's™ ©2026 tous droits réservés 

Email:chacoulsanogo77@gmail.com