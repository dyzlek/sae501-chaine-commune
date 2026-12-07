# SAÉ 5.D01 · Une chaîne, trois regards · dépôt commun

Dépôt partagé par les **six** (trois binômes, un nœud chacun) : la spécification commune de la blockchain et les vecteurs de test. Le code de chaque nœud reste dans le dépôt de son binôme.

BUT MMI 3 · Parcours Développement web · IUT Béziers (Université de Montpellier) · Enseignants : D. Marill, J. Azé, C. Surribas

## Contenu

| Chemin | Rôle |
| --- | --- |
| [docs/spec.md](docs/spec.md) | **Spec commune v1.1**, validée par les trois binômes le 26/11/2026. C'est le contrat entre les nœuds |
| [docs/CHANGELOG.md](docs/CHANGELOG.md) | Historique des versions de la spec |
| [tests/vectors/](tests/vectors/) | Vecteurs de test partagés (spec §10.2) : clés de test, chaînes de départ, un fichier par cas |

## Les binômes

| Nœud | Binôme | Membres |
| --- | --- | --- |
| `noeud-a` | Binôme 1 | Mouhamed Al Amine Bah, Hugo Delpuech |
| `noeud-b` | Binôme 2 | Maxens Sevilla, Rahim Tamhaev |
| `noeud-c` | Binôme 3 | Dylan Belledent, Nicolas Rapuzzi--Pisarczyk |

## Changer la spec (spec §11)

1. N'importe lequel des six ouvre une **pull request** : ce qui change, pourquoi, et les cas de test touchés.
2. **Un membre de chacun des trois binômes** approuve. Sans les trois accords, rien n'est fusionné.
3. Le changement est annoncé sur Discord et au daily suivant, puis noté dans [docs/CHANGELOG.md](docs/CHANGELOG.md).
4. **Gel depuis le lundi 07/12 :** un changement qui casse la compatibilité exige l'accord écrit des six ; une simple précision suit la règle ordinaire.

Personne ne pousse directement sur `main`.

## Déposer ses vecteurs

Chaque binôme ajoute ses cas dans [tests/vectors/](tests/vectors/), un fichier `cas-NN.json` par cas, au format décrit dans le [README des vecteurs](tests/vectors/README.md), par pull request. Répartition (spec §10.2) : binôme 1, vecteurs 3 à 10 et 27 ; binôme 2, vecteurs 11 à 14, 17 à 19, 28, 29 et 31 ; binôme 3, vecteurs 22, 23, 30, 32 et 36 (plus les scénarios de chacun).

## Règles

- **Aucun secret ici :** ni clé Tailscale, ni clé OpenRouter, ni graine privée réelle, ni fichier `.env`. Les seules clés privées du dépôt sont les **clés de test publiques** de la spec (§10.1), qui ne servent qu'à la chaîne d'essai.
- Les clés **publiques** réelles des trois nœuds (spec 2.3.1, 6.1) peuvent être ajoutées à la spec par pull request.
- Dépôt **public**, pour que l'équipe enseignante et les six le lisent sans invitation. La spec §11 prévoyait un dépôt privé : la différence est à valider par les trois binômes (le contenu est déjà public dans le dépôt du binôme 3).
