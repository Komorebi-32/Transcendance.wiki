[[English|Home]] · **Français** (traduction : la version anglaise fait foi)

# Showcase Room : le wiki de l'équipe

Les notes de travail de notre projet ft_transcendence. Le code et la documentation officielle sont dans le [dépôt](https://github.com/Komorebi-32/Transcendance). Ce wiki contient les notes qui changent trop souvent pour passer par une pull request.

> **Ce wiki est public**, comme le dépôt. N'écris jamais ici de mots de passe, de jetons, de données personnelles ni de conversations privées.

## Qu'est-ce qui va où

| Contenu | Où | Comment ça change |
|---|---|---|
| Décisions, docs de la plateforme, contrats, CONTRIBUTING | [`documentation/`](https://github.com/Komorebi-32/Transcendance/tree/main/documentation) dans le dépôt | Par une pull request, relue avec le code qu'elle décrit |
| Comptes rendus de réunion, glossaire, guides pratiques | Ce wiki | Directement : pas de branche, pas de pull request |
| Tâches et bugs | [Issues](https://github.com/Komorebi-32/Transcendance/issues) | Comme au [§6 de CONTRIBUTING](https://github.com/Komorebi-32/Transcendance/blob/main/CONTRIBUTING.fr.md#6-issues) |

Règle simple : si une note décrit comment marche le code, ou garde la trace d'une décision prise par l'équipe, elle va dans le dépôt. Tout le reste peut commencer ici.

## Pages

- [[Comptes rendus]] : une page par réunion, avec ses décisions et ses actions
- [[Glossaire]] : les mots de notre stack, en langage simple
- [[Guides pratiques]] : de courts guides pas à pas

## Modifier le wiki

- **Dans le navigateur :** « Edit » sur n'importe quelle page, ou « New page ». Le message de modification devient le message de commit : fais-lui dire ce qui a changé.
- **En local :** `git clone https://github.com/Komorebi-32/Transcendance.wiki.git`, modifie les fichiers Markdown, puis commite et pousse. Le wiki est un dépôt séparé, donc ces commits ne touchent jamais `main`.
- Le nom d'un fichier est le titre de sa page, avec des tirets à la place des espaces : `Comptes-rendus.md` est la page « Comptes rendus ».
- Pour faire un lien vers une autre page : `[[Nom de la page]]`, ou `[[texte affiché|Nom de la page]]`.
- Chaque page existe en anglais et en français, avec un lien en haut pour changer de langue. Quand tu modifies l'une, mets l'autre à jour dans la même modification. Seule exception, les comptes rendus de réunion : écris-les dans la langue de ton choix, ils ne sont pas traduits.
