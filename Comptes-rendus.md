[[English|Meeting notes]] · **Français** (traduction : la version anglaise fait foi)

# Comptes rendus

Une page par réunion, intitulée `Meeting AAAA-MM-JJ`, pour que les pages se trient par date. Comme chaque page de ce wiki, elle a une version française, intitulée `Réunion AAAA-MM-JJ`, avec un lien en haut pour changer de langue.

## Réunions

Ajoute chaque nouvelle page française en haut de la liste ci-dessous, et sa version anglaise en haut de la liste de [[Meeting notes]]. Copie les titres depuis les pages elles-mêmes plutôt que de les taper : GitHub remplace les tirets d'un titre par un caractère qui leur ressemble (‐), donc un `-` tapé au clavier donne un lien cassé.

- [[Réunion 2026‐12‐21]] : boîte à outils UI, prochaines étapes, cadrage de la v2 (ordre du jour)
- [[Réunion 2026‐12‐11]] : périmètre de la modération de contenu (ordre du jour)
- [[Réunion 2026‐12‐03]] : avancement des groupes, socket.io, qui construit quoi dans la v1

## Modèle

Copie ceci dans une nouvelle page :

```markdown
[[English|Meeting AAAA‐MM‐JJ]] · **Français** (traduction : la version anglaise fait foi)

# Réunion AAAA-MM-JJ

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
