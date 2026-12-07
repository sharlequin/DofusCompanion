<p align="center"><img src="docs/icone.png" width="128" alt=""></p>

<h1 align="center">DofusCompanion</h1>

<p align="center">Petite fenêtre qui reste au-dessus de Dofus et te donne la tournée de récolte la plus courte pour tes métiers, et t'aide à mener tes quêtes.<br>
<em>Outil de fan, non affilié à Ankama.</em></p>

![Aperçu](docs/apercu.jpg)

## Télécharger

1. Va dans **[Releases](../../releases/latest)** et télécharge le fichier `DofusCompanion-….exe`.
2. Range-le dans un dossier à toi (par exemple `Documents\DofusCompanion`) : tes réglages et tes prix seront enregistrés à côté.
3. Lance-le. Au premier lancement, Windows affiche « Windows a protégé votre ordinateur » parce que l'exe n'est pas signé :
   clique **Informations complémentaires**, puis **Exécuter quand même**.

Windows 10 ou 11. Dofus en mode fenêtré pour voir l'app par-dessus.

## Utiliser

1. **Réglages** : entre tes niveaux de métier, glisse les métiers dans l'ordre de priorité, coche les ressources voulues (« Tout ce que je peux » coche tout ce que ton niveau permet), puis **Calculer la tournée**.
2. **Tournée** : la flèche → passe à l'étape suivante et copie la commande `/travel` dans le presse-papier ; colle-la dans le chat du jeu. Les flèches sous les coordonnées disent par où passer depuis l'étape précédente.
3. **Secteurs** : la tournée est découpée en secteurs (une sous-zone, ou un zaap). Clique sur un secteur pour y aller et voir tout ce qu'il contient.
4. **Prix** (facultatif) : tape les prix de l'HDV (`850`, `12k`, `1.5m`), puis **Mettre à jour les étapes**. Ils restent sur ton PC, personne d'autre ne les voit.

5. **Quêtes** :
   - **Importer** : fais des captures de ton journal de quêtes (onglets *Terminées* et *En cours*) et colle-les : l'app lit les noms toute seule.
   - **Suivies** : choisis jusqu'à 10 quêtes. Pour chacune, clique sur l'objectif où tu en es ; l'app montre ses sous-quêtes et les autres quêtes qui demandent le même monstre ou le même objet, avec ce qu'il faut faire pour tout régler d'un coup (ex. « lance-la avant ce combat », « 9 Ardonite en tout »).
   - **Mes quêtes** : tes quêtes en cours et finies. **Chercher** : un monstre, un donjon, un objet ou un PNJ, et les quêtes qui le demandent. Chaque quête a un lien direct vers son guide sur [Dofus pour les noobs](https://www.dofuspourlesnoobs.com).

Une entrée de mine introuvable ? Bouton **« Je ne trouve pas l'entrée »** sous l'étape : l'app l'écarte et recalcule.

## Bon à savoir

- L'app ne touche pas au jeu : elle ne lit rien dans le client et ne clique rien. Elle copie seulement du texte dans le presse-papier.
- On suppose que toutes les ressources sont disponibles (pas de prise en compte des autres joueurs).
- Données du monde, des ressources et des quêtes tirées des fichiers du jeu et de [DofusDB](https://dofusdb.fr).
- La lecture des captures se fait sur ton PC : les images ne partent nulle part.

## Signaler un souci

Onglet **[Issues](../../issues)** → *New issue*, avec une capture d'écran si possible.
