# PROTOCOLE ÉCHO
> Un signal public. Une destination inconnue.

```text
PARTICIPANTS          ILLIMITÉS
PERSONNE CONCERNÉE    1
DIFFICULTÉ           ÉLEVÉE
OUTILS               PAPIER · CRAYON · OBSERVATION
ÉTAT                 FRAGMENTS DÉSORDONNÉS
```

Le réseau a conservé une transmission que personne ne revendique. Son contenu a été réparti entre plusieurs couches. Certaines données sont intactes. D’autres ont été volontairement altérées.

Votre mission : reconstituer une clé de **six chiffres**. Aucun compte à pirater, aucun logiciel à installer, aucun contact extérieur à retrouver. Tout ce qui est nécessaire se trouve sur cette page. Les nombres placés dans les titres servent uniquement à repérer les étapes.

**Règle du protocole : une réponse n’est pas toujours la clé. Elle peut être la manière de lire la suite.** Les indices de secours sont repliés en bas. Notez vos découvertes.

---

## 00 / Le point d’entrée

> Même les lignes ordinaires transportent quelque chose.  
> Ici, les phrases ont l’air de remplir le vide.  
> Rien ne garantit que leur milieu soit utile.  
> Observez plutôt ce qui prend la tête.  
> Il suffit parfois de six départs.  
> Recommencez en descendant.

## 01 / Le terminal retourné

```text
.SAB NE TUAH ED SERTTEL SRUEL ZESIL .C TUAV B SULP A UO SENGIL SEL ZEDRAG
```

## 02 / Le contrôle d’intégrité

Les paquets sont présentés dans leur ordre d’arrivée. Une lettre accompagne chaque paquet ; les paquets corrompus ont aussi des lettres.

| Paquet | A | B | C | Lettre |
|:--|--:|--:|--:|:--:|
| p01 | 7 | 5 | 12 | C |
| p02 | 9 | 4 | 12 | P |
| p03 | 6 | 8 | 14 | E |
| p04 | 3 | 9 | 13 | I |
| p05 | 11 | 4 | 15 | S |
| p06 | 8 | 8 | 17 | E |
| p07 | 2 | 9 | 11 | A |
| p08 | 4 | 7 | 10 | G |
| p09 | 13 | 6 | 19 | R |
| p10 | 5 | 5 | 11 | E |

## 03 / Trois pas de trop

Le mot issu du contrôle d’intégrité désigne le chiffrement de ce fragment. À l’émission, chaque lettre a avancé de **trois places** dans l’alphabet. Après Z, on revient à A. À vous de revenir sur vos pas.

```text
OH PRLV HVW KXLW. OH MRXU HVW GDQV OD JULOOH.
```

## 04 / La grille sans dixième lettre

Deux lettres partagent une case. Les coordonnées commencent par la ligne, puis la colonne. Les chiffres ci-dessous sont des coordonnées, pas des opérations.

| ↓ ligne / colonne → | 1 | 2 | 3 | 4 | 5 |
|:--:|:--:|:--:|:--:|:--:|:--:|
| 1 | A | B | C | D | E |
| 2 | F | G | H | I / J | K |
| 3 | L | M | N | O | P |
| 4 | Q | R | S | T | U |
| 5 | V | W | X | Y | Z |

```text
51 24 33 22 44 / 13 24 33 41
```

## 05 / L’année amputée

La transmission a perdu son siècle. Il n’en reste que deux chiffres, stockés dans une machine qui ne connaît que deux symboles.

```text
POSITION    128  64  32  16   8   4   2   1
ÉTAT          0   0   0   1   0   1   1   0
```

Seules les positions allumées comptent. Additionnez leurs valeurs.

## 06 / Remettre le temps dans l’ordre

Vous disposez maintenant de trois fragments. **L’ordre de découverte n’est pas l’ordre d’assemblage.**

> Le plus court passe avant celui qui le contient.  
> Celui qui contient les deux vient en dernier.  
> Chacun occupe deux places, même lorsqu’une seule suffirait.  
> Aucun signe ne les sépare.

**Contrôle final :** la somme des six chiffres vaut **19**. Ce contrôle confirme une proposition ; il ne suffit pas à la trouver.

Si votre clé ne passe pas ce contrôle, reprenez vos calculs. Si elle le passe, vérifiez aussi l’ordre : plusieurs permutations ont la même somme.

---

## Canal de secours

N’ouvrez qu’un indice à la fois.

<details>
<summary>Indice 1 — Rien ne démarre</summary>

Le début de chacune des six lignes de l’étape 00 forme un mot. Prenez seulement leur première lettre.

</details>

<details>
<summary>Indice 2 — Le terminal ne parle pas</summary>

Lisez la ligne de l’étape 01 depuis son dernier caractère jusqu’au premier. Ne renversez pas seulement l’ordre des mots.

</details>

<details>
<summary>Indice 3 — Trop de paquets</summary>

Pour chaque ligne, calculez A + B. Ne gardez la lettre que si le résultat est égal à C. Conservez l’ordre du tableau.

</details>

<details>
<summary>Indice 4 — Le message reste illisible</summary>

Reculez chaque lettre de trois places : D devient A, E devient B, A devient X. Ne changez ni les espaces ni la ponctuation.

</details>

<details>
<summary>Indice 5 — Les coordonnées</summary>

51 signifie ligne 5, colonne 1. La barre oblique sépare deux mots. Le résultat est un nombre écrit en lettres.

</details>

<details>
<summary>Indice 6 — Deux symboles, une année</summary>

Un 1 active la valeur placée au-dessus. Un 0 l’ignore. Le résultat représente les deux derniers chiffres d’une année.

</details>

<details>
<summary>Indice 7 — L’assemblage</summary>

Le jour est contenu dans le mois, lui-même contenu dans l’année. Utilisez deux chiffres par fragment : JJMMAA.

</details>

---

```text
FIN DE TRANSMISSION
UNE CLÉ RECONSTITUÉE N’EST PAS UN HASARD.
```
