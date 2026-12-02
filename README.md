# Maquette Carnet — projets à horizon

Proposition à valider : donner aux projets de Carnet une **échéance** et un **avancement**, pour
suivre les préparatifs qui s'étalent dans le temps (un voyage, les cadeaux de Noël, un dossier
administratif) sans ajouter un niveau de rangement.

https://codebot-ia.github.io/carnet-maquette/

La page montre :

- la vue Projets, groupée par horizon (« Dans les 30 jours », « Plus tard », « Sans échéance »,
  « Terminés » repliés), avec la barre d'avancement et la prochaine note de chaque projet ;
- une seconde mise en page, « Chronologie », qui aligne les mêmes projets sur une date ;
- la page d'un projet, où les notes sont les étapes, triées par échéance, avec une fiche éditable
  et un champ de saisie ;
- le dialogue de projet réduit à un seul champ ajouté : l'échéance (facultative).

Le vocabulaire est tranché : **projet**, et la vue par défaut est en cartes.

La barre « Maquette » fait varier le **parcours des idées en vrac** — la question restée ouverte :
où dort une idée notée à la volée, qui n'a pas encore de projet ?

- **Boîte à part** : la saisie ne demande aucun projet, l'idée entre dans « En vrac », une ligne par
  idée avec un sélecteur « Ranger… », et la note devient une étape du projet choisi. Modèle : une
  note peut exister sans projet.
- **Projet fourre-tout** : « Idées en vrac » est un projet ordinaire, posé dans « Sans échéance » ;
  ranger, c'est déplacer la note vers un autre projet. Aucun changement de modèle.
- **Un projet par idée** : pas de vrac du tout, chaque idée notée devient un projet d'une ligne.

Chaque parcours s'essaie dans la page (saisie, rangement depuis la ligne ou depuis la fiche de la
note), et son coût est écrit sous la vue.

Les données sont fictives et le disent en pied de page. Ce dépôt ne contient que la maquette :
après validation, l'implémentation se fait sur une branche du dépôt de l'application, et cette
page reste dans l'historique.
