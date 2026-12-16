# INPT · Prusa Knowledge Assistant

Le RAG de la séance 2, sorti du notebook : un moteur Python (`rag/`), une interface Streamlit (`app.py`), deux modes d'exécution (`local` et `cloud`). C'est la base que votre équipe fera évoluer jusqu'à la séance 7.

Le déroulé du TP est dans `docs/TP_SEANCE_03.md`. Ce fichier-ci sert de référence pour l'installation et le dépannage.

## Installation locale

Prérequis : Python 3.12 (64 bits), Git, une clé Groq. Pas de GPU.

Linux / macOS :

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install torch --index-url https://download.pytorch.org/whl/cpu   # à sauter sur macOS
python -m pip install -r requirements-local.txt
cp .env.example .env
```

Windows (PowerShell) :

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install torch --index-url https://download.pytorch.org/whl/cpu
python -m pip install -r requirements-local.txt
Copy-Item .env.example .env
```

La ligne `torch` installe la version CPU (~200 Mo). Sans elle, pip prend la version CUDA (~3 Go) sous Linux et Windows. Sur macOS, sauter cette ligne : la version standard est déjà CPU.

Si PowerShell refuse d'activer le venv, remplacer `python` par `.\.venv\Scripts\python.exe` dans toutes les commandes.

Ouvrir `.env`, coller la clé Groq après `GROQ_API_KEY=`, laisser `RAG_MODE=local`.

## Commandes

```bash
python -m pytest -q                  # 9 tests, hors ligne, sans clé
python -m rag.ingestion              # construit .index/ : 465 passages
python -m streamlit run app.py       # http://localhost:8501
```

Au premier lancement, l'ingestion télécharge E5-small (~470 Mo) puis encode le corpus sur le CPU : compter quelques minutes. Ensuite l'index `.index/` reste sur le disque.

Réindexer tout : `python -m rag.ingestion --replace`. À ne lancer que sur votre propre index.

## Modes local et cloud

| | `local` | `cloud` |
|---|---|---|
| Stockage vectoriel | Qdrant embarqué, dossier `.index/` | index Pinecone `prusa-v1` |
| Embeddings | E5-small (384 d.), calculés sur votre machine | E5-large (1024 d.), calculés par Pinecone |
| Dépendances | `requirements-local.txt` | `requirements.txt` (sans PyTorch) |
| Configuration | `.env` | `.env.cloud` sur le poste, Secrets sur Streamlit |

`config.py` lit, dans cet ordre : les variables déjà définies (terminal ou Secrets Streamlit), puis `.env.cloud`, puis `.env`. La première valeur trouvée gagne. Donc dès que `.env.cloud` existe, l'application et l'ingestion passent en cloud. Pour revenir au local sans rien supprimer :

```bash
RAG_MODE=local python -m streamlit run app.py              # Linux / macOS
$env:RAG_MODE="local"; python -m streamlit run app.py      # PowerShell
```

## Structure

| Fichier | Rôle |
|---|---|
| `app.py` | interface, sessions, cache des ressources |
| `config.py` | lecture de la configuration |
| `rag/conversation.py` | un tour : reformulation, recherche, génération |
| `rag/retrieval.py` | dense, BM25, fusion RRF |
| `rag/generation.py` | contexte numéroté, prompt, appel Groq |
| `rag/embeddings.py` | E5-small local |
| `rag/store.py` | `QdrantStore` (local) et `PineconeStore` (cloud), mêmes méthodes |
| `rag/ingestion.py` | extraction, découpage 260/40, indexation |
| `tests/` | tests hors ligne |
| `ci/ci.yml` | workflow GitHub Actions, à activer au TP5 |

`rag/` n'importe jamais Streamlit. On pourra mettre une API devant ce moteur sans le réécrire.

## Dépannage

| Symptôme | Cause probable | Correction |
|---|---|---|
| `Index absent : exécuter python -m rag.ingestion` | ingestion pas encore faite (ou faite dans l'autre mode) | lancer l'ingestion dans le mode affiché par l'app |
| erreur de verrou sur `.index/` | Streamlit et l'ingestion ouvrent l'index en même temps | arrêter Streamlit (Ctrl+C), relancer l'ingestion |
| `Index non vide. --replace ...` | l'index contient déjà des passages | `python -m rag.ingestion --replace` si c'est bien le vôtre |
| `Initialisation impossible : Configurer GROQ_API_KEY` | clé vide dans `.env` | coller la clé, relancer Streamlit |
| `Requête échouée (AuthenticationError)` | clé Groq invalide ou tronquée | recopier la clé complète |
| `Requête échouée (RateLimitError)` | quota Groq par minute dépassé | attendre une minute |
| l'app affiche `● Cloud` alors que vous voulez du local | `.env.cloud` existe | `RAG_MODE=local` devant la commande (voir plus haut) |
| pip télécharge plusieurs Go | PyTorch CUDA installé | désinstaller torch, réinstaller avec la ligne CPU |
| `File does not exist: app.p` | faute de frappe | `python -m streamlit run app.py` |

## Données

Le corpus de `data/corpus/` est fourni pour le cours uniquement. Il ne va ni dans Git, ni sur une application publique. Les passages affichés par l'app sont des extraits de ce corpus : même règle.

Ne pas utiliser les réponses de ce démonstrateur comme conseil de maintenance réel.
