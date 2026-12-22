# Séance 4 • Évaluation du RAG Prusa
Neema Zinoun • INPT

[Dépôt privé](https://github.com/neemaaaaa/inpt-prusa-rag) • [Application](https://inpt-prusa-rag-a5gmwjdmaaqhzw7qjaqilb.streamlit.app/)

## 1. Observer les requêtes

L’index Qdrant local contient 465 passages. Groq a généré les réponses et Pinecone a reclassé les candidats des deux derniers essais. Langfuse n’est pas configuré. Les durées viennent de rag_turn et des diagnostics Python, en millisecondes. Les trois premières lignes utilisent le chemin V1, les cinq suivantes activent le routeur.

| Question | Total | Routage ou réécriture | Recherche | Génération | Tokens d’entrée de la génération | Passages | Citations |
|---|---:|---:|---:|---:|---:|---:|---|
| Peut-on nettoyer une plaque texturée avec de l'acétone ? | 1470 | 0 | 404 | 1066 | 1155 | 5 | [1, 2] |
| Et sur une plaque lisse ? | 1667 | 505 | 343 | 819 | 1137 | 5 | [1, 3, 4] |
| bonjour | 905 | 0 | 336 | 569 | 623 | 5 | [] |
| bonjour | 0 | 0 | 0 | 0 | 0 | 0 | [] |
| Peut-on nettoyer une plaque texturée avec de l'acétone ? | 3393 | 450 | 2087 | 855 | 1155 | 5 | [1, 2] |
| Quelle est la vitesse maximale de la Bambu Lab X1 Carbon ? | 4665 | 315 | 3928 | 421 | 1256 | 5 | [] |
| Quand faut-il refaire la calibration de la première couche ? | 4568 | 477 | 2769 | 1321 | 1398 | 5 | [1, 2] |
| Quel est le nouveau seuil d'arrêt sur température ambiante dans le firmware 3.14.1 ? | 1919 | 519 | 841 | 558 | 951 | 5 | [] |

La relance devient « Peut-on nettoyer une plaque lisse avec de l’acétone ? ». Sans routeur, « bonjour » lance une recherche inutile. La règle locale traite la salutation en moins d’une milliseconde à la précision du chronomètre, sans appel à Groq. Sur la question de l’acétone, le routeur consomme 459 tokens en entrée et 29 en sortie.

## 2. Rechercher une preuve

Le rappel à k mesure la part des questions pour lesquelles la preuve attendue figure dans les k premiers résultats. Le rang réciproque vaut 1/rang, ou zéro si la preuve manque. Sur 27 questions autonomes, e11 est exclue car la note supplémentaire manque dans la copie locale.

| Mode | R@1 | R@5 | MRR | Médiane en ms |
|---|---:|---:|---:|---:|
| Dense | 0,48 | 0,63 | 0,56 | 43 |
| BM25 | 0,41 | 0,59 | 0,48 | 66 |
| Hybride | 0,52 | 0,70 | 0,62 | 145 |

- e05 illustre un gain par rapport au dense. BM25 classe la preuve première et la fusion la place deuxième au lieu de sixième.
- e03 montre une dégradation. La preuve est première en dense, absente du classement BM25 évalué et huitième après fusion.
- e08 reste sans preuve dans les trois classements. Examiner le découpage et le nombre de candidats avant de modifier le prompt.

## 3. Router les messages

Le routeur obtient 9/11. Pour r01, il sollicite une précision au lieu de résoudre la relance. Pour r08, le repli traite une demande vague comme une question autonome après 35 059 ms. Les exemples du prompt distinguent la relance sur la courroie Y et une question technique précédée d’une salutation.

## 4. Contrôler les citations

Pour l’acétone, deux références sont citées sur cinq passages retrouvés. Pour la Bambu Lab X1 Carbon, la réponse s’abstient et ne cite aucune source. Les meilleurs scores denses avec preuve au premier rang vont de 0,877 à 0,918. Les questions hors corpus vont de 0,856 à 0,893. Les intervalles se recouvrent, donc un seuil unique ne sépare pas les deux groupes.

## 5. Reclasser les candidats

Sur la seconde exécution, le dense passe de 0,48 à 0,69 au premier rang et de 83 à 730 ms en médiane. La recherche hybride passe de 0,52 à 0,67 et de 263 à 957 ms. La mesure regroupe la recherche et le reclassement. Cette dépense se justifie surtout quand une seule preuve doit être lue en priorité.

Dans le fichier de référence local, t06 remonte de 7 à 2 en dense, e02 recule de 1 à 2 en hybride et e08 reste introuvable. Le reclassement ne peut ajouter une preuve absente de ses candidats.

## 6. Juger les réponses

Sortie de la comparaison des réponses de référence du cours.

~~~
35 questions communes (38 avant, 35 après)

  route_ok         changements : a01 ✓, a02 ✓, a03 ✓, c01 ✓, c02 ✓, c03 ✓, c04 ✓
  abstain_ok       changements : e06 ✓, e08 ✗, e10 ✗
  evidence_cited   changements : e02 ✗, f02 ✗, t06 ✓

  juge LLM sur 28 questions communes (indicatif, pas une vérité)
  correct       0.66 → 0.71   en baisse : e05
  faithful      0.89 → 0.89   en baisse : f05, t07
  citations_ok  0.93 → 0.93   en baisse : e03, t05
~~~

| Cas | Justesse / fidélité / citations | Relecture |
|---|---|---|
| t07 | 1 / 0 / 1 | Accord. Les opérations principales sont justes mais la recommandation supplémentaire dépasse la preuve citée. |
| f05 | 0 / 0 / 1 | Accord. Reconnaître un appareil dans un journal ne signifie pas que le Zero W est pris en charge. |
| e03 | 1 / 1 / 0 | Accord. La troisième citation ne permet pas de justifier l’affirmation sur le Zero W. |

Les deux questions ont été rejouées via rag_turn. t07 énumère de nouveau les changements de matériel et le déplacement, puis ajoute une recommandation de recalibration. e08 reproduit l’abstention de référence, alors que la réponse attendue vaut 80 °C.

## Livraison

18 tests locaux réussis. Aucune trace Langfuse distante vérifiée. La V2 évite la recherche sur les salutations et améliore le premier rang, mais augmente le délai et conserve des erreurs de citation.
