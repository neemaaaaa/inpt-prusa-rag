# Séance 3 · Industrialisation du RAG Prusa

Compte GitHub indiqué : neemaaaaa  
Application locale : http://localhost:8501

## 1. Référence locale

9 tests réussis. Mesures sur une copie de l’index Qdrant de 465 passages, sans filtre ni historique. Les durées couvrent uniquement la recherche. La section 2 complète ces résultats avec les essais Groq. La pertinence de chaque citation reste à contrôler manuellement.

| Question | Méthode | k | Passages par ordre de pertinence | ms |
|---|---|---:|---|---:|
| Peut-on nettoyer une plaque texturée avec de l'acétone ? | dense | 5 | first_layer · sec.6: Acétone / partie 1/1<br>first_layer · sec.5: Du liquide vaisselle et de l'eau / partie 1/1<br>first_layer · sec.8: Resurfaçage / partie 2/2<br>first_layer · sec.7: Colle / partie 2/2<br>first_layer · sec.8: Resurfaçage / partie 1/2 | 585 |
| Peut-on nettoyer une plaque texturée avec de l'acétone ? | bm25 | 5 | first_layer · sec.8: Resurfaçage / partie 2/2<br>calibration · sec.2: Calibration de la première couche (i3) / partie 3/4<br>first_layer · sec.6: Acétone / partie 1/1<br>first_layer · sec.5: Du liquide vaisselle et de l'eau / partie 1/1<br>first_layer · sec.8: Resurfaçage / partie 1/2 | 281 |
| Peut-on nettoyer une plaque texturée avec de l'acétone ? | hybrid | 5 | first_layer · sec.6: Acétone / partie 1/1<br>first_layer · sec.8: Resurfaçage / partie 2/2<br>first_layer · sec.5: Du liquide vaisselle et de l'eau / partie 1/1<br>first_layer · sec.8: Resurfaçage / partie 1/2<br>calibration · sec.2: Calibration de la première couche (i3) / partie 4/4 | 241 |
| Comment calibrer la première couche de ma MK3S+ ? | dense | 5 | calibration · sec.2: Calibration de la première couche (i3) / partie 1/4<br>calibration · sec.1: <!-- Source officielle Prusa Help : https://help.prusa3d.com/fr/articl / partie 1/1<br>calibration · sec.9: Quand exécuter la Calibration de la première couche / partie 1/1<br>first_layer · sec.10: La buse est trop proche/éloignée de la plaque (MK2/S, MK2.5/S, MK3/S/+ / partie 1/2<br>handbook_mk3s_fr · p.27 / partie 1/3 | 54 |
| Comment calibrer la première couche de ma MK3S+ ? | bm25 | 5 | handbook_mk3s_fr · p.25 / partie 3/3<br>calibration · sec.8: Jetez un œil à la buse / partie 1/1<br>calibration · sec.2: Calibration de la première couche (i3) / partie 1/4<br>first_layer · sec.3: Comment préparer votre surface d'impression / partie 1/1<br>handbook_mk3s_fr · p.35 / partie 2/3 | 161 |
| Comment calibrer la première couche de ma MK3S+ ? | hybrid | 5 | calibration · sec.2: Calibration de la première couche (i3) / partie 1/4<br>calibration · sec.9: Quand exécuter la Calibration de la première couche / partie 1/1<br>first_layer · sec.10: La buse est trop proche/éloignée de la plaque (MK2/S, MK2.5/S, MK3/S/+ / partie 1/2<br>calibration · sec.8: Jetez un œil à la buse / partie 1/1<br>handbook_mk3s_fr · p.20 / partie 2/4 | 207 |
| Que s'est-il passé dans l'incident OctoPrint #5201 ? | dense | 5 | issue5201 · sec.14: Commentaire 2 (2025-10-13) / partie 1/2<br>issue5201 · sec.2: Description du problème / partie 1/1<br>issue5201 · sec.1: OctoPrint #5201 — Connexion série bloquée (rapport communautaire) / partie 1/1<br>issue5201_log · 2025-10-13 07:24 / L89-L89 / partie 1/1<br>issue5201 · sec.13: Commentaire 1 (2025-10-13) / partie 1/1 | 54 |
| Que s'est-il passé dans l'incident OctoPrint #5201 ? | bm25 | 5 | handbook_mk3s_fr · p.57 / partie 2/3<br>issue5201 · sec.16: Commentaire 4 (2025-10-13) / partie 1/1<br>handbook_mk3s_fr · p.51 / partie 1/2<br>handbook_mk3s_fr · p.20 / partie 3/4<br>handbook_mk3s_fr · p.42 / partie 2/3 | 171 |
| Que s'est-il passé dans l'incident OctoPrint #5201 ? | hybrid | 5 | issue5201 · sec.1: OctoPrint #5201 — Connexion série bloquée (rapport communautaire) / partie 1/1<br>issue5201 · sec.14: Commentaire 2 (2025-10-13) / partie 1/2<br>handbook_mk3s_fr · p.57 / partie 2/3<br>issue5201 · sec.2: Description du problème / partie 1/1<br>issue5201 · sec.16: Commentaire 4 (2025-10-13) / partie 1/1 | 221 |
| Que s'est-il passé dans l'incident OctoPrint #5201 ? | hybrid | 1 | issue5201 · sec.1: OctoPrint #5201 — Connexion série bloquée (rapport communautaire) / partie 1/1 | 209 |
| Que s'est-il passé dans l'incident OctoPrint #5201 ? | hybrid | 10 | issue5201 · sec.1: OctoPrint #5201 — Connexion série bloquée (rapport communautaire) / partie 1/1<br>issue5201 · sec.6: Version of OctoPrint / partie 1/1<br>issue5201 · sec.7: Operating system running OctoPrint / partie 1/1<br>issue5201 · sec.14: Commentaire 2 (2025-10-13) / partie 1/2<br>handbook_mk3s_fr · p.57 / partie 2/3<br>issue5201 · sec.2: Description du problème / partie 1/1<br>issue5201 · sec.16: Commentaire 4 (2025-10-13) / partie 1/1<br>handbook_mk3s_fr · p.51 / partie 1/2<br>issue5201_log · 2025-10-13 07:24 / L89-L89 / partie 1/1<br>handbook_mk3s_fr · p.20 / partie 3/4 | 224 |

Pour l’acétone, le dense et l’hybride classent le passage 217 en tête, contre 221 pour BM25. Pour la première couche, le passage 243 est premier en dense et en hybride, troisième en BM25. Sur #5201, les trois méthodes ont des premiers résultats différents.

Sur #5201 en hybride, 371 reste premier pour k = 1, 5 et 10. À k = 10, 376 et 377 prennent les rangs 2 et 3. La fusion RRF travaille sur max(3k, 12) candidats par méthode. Un changement de k peut donc modifier le classement des premiers résultats.

**Suivi après la question MK3S+** — « Et si elle est trop écrasée ? » a été testé sans reformulation. La requête autonome produite avec historique reste à relever.

**État et persistance** — Streamlit partage le retriever, l’encodeur, la connexion et le client Groq via le cache de ressources. Chaque appel BM25 relit les passages et reconstruit son index lexical. Le processus conserve en mémoire les échanges de chaque session, dont les six derniers messages servent au modèle. Un redémarrage vide ce cache et les historiques, tandis que Qdrant persiste sur disque. Analyse du code, sans arrêt de la session active.

## 2. Cloud et local

La comparaison porte sur deux index de 465 passages. Le programme tourne sur le poste dans les deux cas. Les temps ci-dessous mesurent uniquement la recherche. Les appels à Groq et le chargement de la page sont exclus. Cette série avec génération complète la série initiale de recherche seule.

| Question | Méthode | k | Qdrant (ms) | Pinecone (ms) | Premier document distant | Même classement |
|---|---|---:|---:|---:|---|---|
| Acétone | dense | 5 | 41 | 1373 | first_layer | non |
| Acétone | bm25 | 5 | 54 | 20730 | first_layer | oui |
| Acétone | hybrid | 5 | 91 | 19850 | first_layer | non |
| Première couche | dense | 5 | 32 | 549 | calibration | non |
| Première couche | bm25 | 5 | 60 | 19502 | handbook_mk3s_fr | oui |
| Première couche | hybrid | 5 | 87 | 19696 | calibration | non |
| Incident 5201 | dense | 5 | 27 | 367 | issue5201 | non |
| Incident 5201 | bm25 | 5 | 186 | 21791 | handbook_mk3s_fr | oui |
| Incident 5201 | hybrid | 5 | 134 | 22256 | issue5201 | non |
| Acétone | hybrid | 1 | 112 | 17032 | first_layer | non |
| Acétone | hybrid | 10 | 115 | 19804 | first_layer | non |
| Relance | hybrid | 5 | 116 | 13812 | handbook_mk3s_fr | non |
| Salutation | hybrid | 5 | 108 | 23246 | issue4825 | non |
| Identité | hybrid | 5 | 86 | 21293 | issue4825 | non |
| SuperPINDA | hybrid | 5 | 253 | 13860 | handbook_mk3s_fr | non |
| Firmware et port | hybrid | 5 | 94 | 24284 | issue5201 | non |
| Bambu Lab | hybrid | 5 | 125 | 17298 | handbook_mk3s_fr | non |
| Relance ambiguë | hybrid | 5 | 94 | 33952 | issue4825 | non |
| Code avant ajout | hybrid | 5 | 89 | 25992 | issue4825 | non |

BM25 conserve les trois classements à k = 5. À chaque requête, le programme relit les passages et reconstruit BM25. Avec Pinecone, la lecture paginée implique des appels réseau. Pour la question sur l’acétone, le temps passe de 54 à 20 730 ms. Le dense utilise E5-small en 384 dimensions localement et E5-large en 1 024 dimensions à distance. Le changement de modèle peut modifier les rangs et donc la fusion.

Pour la calibration, BM25 distant renvoie cinq passages mais Groq atteint la limite de 1 024 tokens sans texte de réponse. Le diagnostic indique une fin de génération par limite de longueur. Sur la relance ambiguë, le modèle a demandé une précision. Pour la question hors corpus sur Bambu Lab, il a signalé l’absence de preuve.

Deux sessions locales Streamlit AppTest ont conservé des historiques distincts. La première contenait un échange et la deuxième aucun. La relance sur la première couche a été reformulée avec la MK3S+ et cinq sources. Le bouton de nouvelle conversation a vidé l’historique.

## 3. Déploiement et mise à jour

Le test local sur une copie a vérifié le SHA-256 de la note, la conservation des textes aux 465 identifiants existants et le passage à 466. Pour la question sur le code de suivi, la recherche hybride classe tp_atelier en tête avec ATELIER-872. La réponse citée et la mise à jour sans redéploiement restent à vérifier sur le cloud.

Contrôles distants en attente : disponibilité après arrêt local, trois méthodes, indépendance des onglets, sources, absence de secrets visibles, refus en navigation privée, démarrage à froid et latence à chaud.

## 4. Diagnostic des anomalies

Les observations décrivent les passages fournis au modèle. Aucune réponse générée n’est attribuée au modèle sans appel réussi.

### 1. Salutation envoyée à la recherche

**Bonjour, comment vas-tu ?** — Hybride, k = 5, sans filtre, 283 ms.

first_layer · sec.11: Vitesse et température / partie 1/1<br>first_layer · sec.3: Comment préparer votre surface d'impression / partie 1/1<br>issue4825 · sec.9: How to reproduce / partie 1/1<br>thermal · sec.3: Comment cela fonctionne / partie 1/2<br>issue4825 · sec.11: Files / partie 1/1

**Diagnostic** — La vitesse et la température arrivent en tête. Aucun routage ne sépare les salutations des questions techniques avant la recherche dans rag_turn.

### 2. Question hors corpus

**Comment calibrer la Bambu Lab X1 Carbon ?** — Hybride, k = 5, sans filtre, 219 ms.

handbook_mk3s_fr · p.20 / partie 2/4<br>calibration · sec.2: Calibration de la première couche (i3) / partie 1/4<br>handbook_mk3s_fr · p.26 / partie 1/2<br>handbook_mk3s_fr · p.25 / partie 3/3<br>thermal · sec.1: <!-- Source officielle Prusa Help : https://help.prusa3d.com/fr/articl / partie 1/1

**Diagnostic** — Aucun des cinq passages ne mentionne Bambu. Le premier concerne un capteur de filament Prusa. La recherche dense et la fusion ne disposent pas de seuil de rejet. Une abstention du modèle reste possible.

### 3. Incident mal ciblé

**Quel firmware et quel port série sont indiqués dans l’incident #5201 ?** — Hybride, k = 5, sans filtre, 228 ms.

handbook_mk3s_fr · p.37 / partie 2/3<br>issue5201 · sec.14: Commentaire 2 (2025-10-13) / partie 1/2<br>handbook_mk3s_fr · p.75 / partie 3/3<br>handbook_mk3s_fr · p.14 / partie 1/3<br>handbook_mk3s_fr · p.46 / partie 1/3

**Diagnostic** — Quatre résultats proviennent du manuel. Le seul passage du ticket, classé deuxième, évoque un réglage de connexion. Le premier passage ne permet pas d’attribuer un firmware et un port à cet incident. La recherche ne restreint pas les sources au numéro du ticket.

### Autres essais

| Question | Passages hybrides à k = 5 | ms |
|---|---|---:|
| Qui es-tu ? | issue5189 · sec.2: Description du problème / partie 1/1<br>handbook_mk3s_fr · p.16 / partie 2/2<br>issue4825 · sec.2: Description du problème / partie 1/1<br>handbook_mk3s_fr · p.42 / partie 2/3<br>calibration · sec.3: Plaque lisse / partie 1/1 | 254 |
| Quel est le principe de fonctionnement de la SuperPINDA ? | handbook_mk3s_fr · p.22 / partie 3/4<br>handbook_mk3s_fr · p.22 / partie 4/4<br>handbook_mk3s_fr · p.22 / partie 2/4<br>handbook_mk3s_fr · p.45 / partie 2/4<br>handbook_mk3s_fr · p.21 / partie 2/4 | 243 |
| Et si elle est trop écrasée ? | calibration · sec.4: Trop haute / partie 1/1<br>calibration · sec.5: Trop basse / partie 1/1<br>issue5189 · sec.2: Description du problème / partie 1/1<br>issue4825 · sec.2: Description du problème / partie 1/1<br>calibration · sec.7: Plaque texturée / partie 1/1 | 198 |

Les cinq passages sur SuperPINDA mentionnent la sonde. Cela ne garantit pas une explication du principe physique. Les six questions rapprochées à k = 1 ont reçu une réponse. Sur la série longue, les essais locaux 8 et 15 ont rencontré une erreur HTTP 429. Les reprises espacées ont permis de terminer les 19 essais.
