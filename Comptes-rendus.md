[[English|Meeting notes]] · **Français** (traduction : la version anglaise fait foi)

# Comptes rendus

Une page par réunion, intitulée `Meeting AAAA-MM-JJ`, pour que les pages se trient par date. Écris-la en anglais ou en français : les comptes rendus ne sont pas traduits.

## Réunions

La liste des réunions est tenue à un seul endroit, sur la page anglaise : [[Meeting notes]]. Ajoute chaque nouvelle page en haut de cette liste. Copie son titre depuis la page elle-même plutôt que de le taper : GitHub remplace les tirets d'un titre par un caractère qui leur ressemble (‐), donc un `-` tapé au clavier donne un lien cassé.

## Modèle

Copie ceci dans une nouvelle page :

```markdown
# Meeting AAAA-MM-JJ

**Présents :**
**Objectif :**

## Décisions

-

## Actions

| Qui | Quoi | Issue |
|---|---|---|
|  |  | # |

## Questions ouvertes

-
```

## Après la réunion

- Chaque action devient une [issue](https://github.com/Komorebi-32/Transcendance/issues), pour qu'elle apparaisse sur le tableau et que quelqu'un s'en charge.
- Une décision qui change la stack, le modèle de données ou un contrat a aussi sa fiche de décision dans [`documentation/decisions/`](https://github.com/Komorebi-32/Transcendance/blob/main/documentation/decisions/README.fr.md), par une pull request. Fais un lien vers elle depuis la page de la réunion.
