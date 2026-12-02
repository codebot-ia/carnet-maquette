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

La deuxième question ouverte est celle des **idées qui ne sont pas encore des étapes** : un cadeau
encore flou, un resto qu'on verra sur place. La barre « Maquette » fait varier ce modèle :

- **Dans le projet** (proposition) : la page d'un projet a deux zones. Les **étapes** se datent, se
  cochent et comptent dans l'avancement ; les **idées** vivent dessous en pastilles, sans échéance et
  hors de la barre. « En faire une étape » fait passer une idée dans les étapes le jour où c'est
  décidé. Un champ sur la note (idée / étape), « étape » par défaut : aucune note existante ne bouge.
  Chaque idée peut porter un **groupe facultatif** — une personne pour Noël, un type pour un voyage
  (« Restos », « Boutiques ») — et les idées se rangent alors en tuiles par groupe. Texte libre, avec
  les groupes du projet déjà utilisés en suggestion ; une idée sans groupe reste avec les autres.
- **Projet + boîte** : pareil, plus une boîte d'entrée pour une idée qui n'a pas encore de projet.
- **Tout mêlé (aujourd'hui)** : une seule liste, les idées comptent comme des étapes. C'est ce que
  la maquette propose de corriger.

Une seconde bascule règle la **forme** des idées dans la page projet : pastilles (compact, posé) ou
lignes (aligné sur les étapes).

Les données sont fictives et le disent en pied de page. Ce dépôt ne contient que la maquette :
après validation, l'implémentation se fait sur une branche du dépôt de l'application, et cette
page reste dans l'historique.
