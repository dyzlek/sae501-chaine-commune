# Vecteurs de test partagés · spec v1.1 §10.2

> Les clés de ce dossier sont les **clés de test publiques** de la spec (§10.1). Ne jamais les utiliser en vrai.

Tous les cas se jouent sur la **chaîne d'essai** (bloc zéro `9af1db54…`, clés de test). Heure simulée par défaut : `1796889615000` (10/12/2026, 08:00:15 UTC), sauf quand le cas donne la sienne.

## Fichiers communs

| Fichier | Rôle |
| --- | --- |
| `cles-de-test.json` | Graines privées et clés publiques de test (§10.1) |
| `chaines.json` | Chaînes de départ, toutes valides : `genese`, `genese+bloc1` (bloc 1 de §2.2), `chaine-12`, `fourche-petite`, `fourche-grande` |
| `cas-NN.json` | Un fichier par cas, numéroté comme dans la table 10.2 |

## Format d'un cas

```json
{
  "version_spec": "1.1",
  "numero": 23,
  "nom": "…",
  "section": "3.2.10",
  "type": "requete",
  "etat_initial": { "chaine": "genese+bloc1", "file_d_attente": [], "heure_du_noeud": 1796889672000 },
  "etapes": [
    { "requete": { "methode": "POST", "chemin": "/api/v1/blocks", "corps": { } }, "attendu": { "statut": 422, "error": "SAME_PRODUCER" } }
  ],
  "explication": "…"
}
```

- `etat_initial.chaine` : nom d'une chaîne de `chaines.json` à charger avant le cas.
- `etat_initial.heure_du_noeud` : heure à donner au nœud (ms). Il faut pouvoir **injecter l'horloge** en test. Une étape peut porter sa propre `heure_du_noeud` (cas 32).
- `requete.corps_brut` : texte envoyé tel quel, au lieu d'un JSON (cas 36).
- `attendu.statut` et `attendu.error` : seuls le statut HTTP et le code sont contractuels (§6.2), jamais le `detail`.
- `type` : `requete` (rejouable seul), `recuperation_de_file` (avec un pair simulé) ou `scenario` (en direct sur le réseau, paliers 2 et 3 de §10).

## Les cas présents

| N° | Binôme | Type | Attendu |
| --- | --- | --- | --- |
| 11 | 2 | requête | Bloc 1 avec `producer = noeud-b`, recalculé et signé par `noeud-b` : `422 WRONG_PRODUCER` |
| 12 | 2 | requête | `messages_hash` à zéro, recalculé : `422 BAD_MESSAGES` ; sans recalcul : `422 BAD_HASH` |
| 13 | 2 | requête | Bloc 1 de 51 messages valides triés : `422 BAD_MESSAGES` |
| 14 | 2 | requête | Bloc 2 avec le message du bloc 1 : `422 DUPLICATE` (heure du nœud `1796889625000`) |
| 16 | 2 | scénario | Nœud à 0, pair à 12 (`chaine-12`) : le nœud arrive à 12. Heure de départ `1796889835000`, sinon la borne future refuse la chaîne avant le 10/12 |
| 17 | 2 | requête | 41 messages d'un même pair en une minute : le 41e reçoit `429 RATE_LIMIT` |
| 18 | 2 | requête | Bloc 2 dans le même créneau que le bloc 1 : `422 BAD_TIMESTAMP` (heure du nœud `1796889619000`) |
| 19 | 2 | requête | « Café à Béziers 🎨 » : `id = cd52fdfe…` (calcul détaillé dans le cas), puis `201` |
| 20 | 3 | scénario | Redémarrage des trois : sortie de `SYNCING` en 60 s au plus, même tête après une minute |
| 21 | 3 | scénario | Aucun pair ne répond : 10 essais, sortie de `SYNCING`, aucun bloc |
| 22 | 3 | récupération de file | Message vieux de 120 s pris par `GET /messages/pending` ; refusé par `POST` (`422 BAD_TIMESTAMP`) |
| 23 | 3 | requête | `422 SAME_PRODUCER` (heure du nœud `1796889672000`) |
| 24 | 3 | scénario | Nœud coupé des deux pairs : aucun bloc, reprise au retour d'un pair |
| 25 | 3 | scénario | Envoi raté : le pair a le message au sondage suivant |
| 26 | 3 | scénario | Fourche de même hauteur, ma tête est la plus petite : je garde ma chaîne |
| 28 | 2 | requête | Trois messages, dont deux à la même milliseconde triés par `id` : `201`, même `hash` chez les trois |
| 29 | 2 | requête | Les deux messages de même milliseconde inversés, recalculé : `422 BAD_MESSAGES` |
| 30 | 3 | requête | 280 emojis : `201` ; 281 : `422 MESSAGE_LIMITS` |
| 31 | 2 | requête | Contenu pas en NFC (`e` + U+0301), recalculé et signé : `201` |
| 32 | 3 | requête | Bloc 1 à 6 s dans le futur puis 31 s dans le passé : `422 BAD_TIMESTAMP` deux fois |
| 34 | 2 | scénario | Horloge à 10 s des deux pairs : aucun bloc ni message signé ; reprise quand l'écart repasse sous 2 s |
| 36 | 3 | requête | Nœud en `SYNCING` : `503 SYNCING` avant `400` et `422` |

**À venir :** les cas du binôme 1 (3 à 10, 27, scénarios 15, 33, 35).

## Outils du binôme 3

- `node tests/vectors/generer.mjs` (Node.js 24, sans dépendance) : retrouve d'abord 15 valeurs de la spec, puis recalcule les cas 20, 23, 30, 32 et 36.
- `python tests/vectors/verifier.py` (Python 3, `cryptography`) : contrôle indépendant des règles 3.1 et 3.2 sur les cas 23, 30, 32 et 36.

## Outils du binôme 2

Dans le dépôt du binôme 2 ([MaxX-J/SAE-une-chaine-trois-regards](https://github.com/MaxX-J/SAE-une-chaine-trois-regards), dossier `tests/vectors/`, en relecture dans sa PR 97 jusqu'à sa fusion) :

- `generer.ts` recalcule les cas 11 à 14, 16 à 19, 28, 29, 31 et 34 avec le code du nœud `noeud-b` ;
- `verifier.py` (Python 3, **bibliothèque standard seulement**) : contrôle indépendant des empreintes, des règles 3.1 et 3.2 et d'Ed25519 (RFC 8032). Il rejoue les étapes de tous les cas `requete` d'un dossier : `python verifier.py <ce dossier>`.

Ces fichiers ne remplacent pas le calcul de chaque nœud : chaque binôme les rejoue sur le sien.
