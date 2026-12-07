# Choix techniques — Squad Groupe 2

| Catégorie | Choix | Alternative écartée | Justification (1 ligne) |
| :--- | :--- | :--- | :--- |
| **Backend** | Python (FastAPI) | Node.js / Spring Boot | Standard de l'écosystème IA/RAG, rapide et doté d'une documentation API automatique. |
| **Frontend** | Streamlit | React / Vue / Angular | Permet de créer une interface de chat et d'upload PDF en 100 % Python sans complexité CSS/JS. |
| **Base de données** | SQLite | PostgreSQL / MongoDB | Fichier local sans serveur externe à installer, idéal pour stocker les métadonnées des PDF. |
| **Base vectorielle** | ChromaDB | FAISS / Qdrant | S'installe via `pip`, persiste sur disque et gère nativement les métadonnées (fichier et page). |
| **Modèle de langage (LLM)** | API Groq / Gemini | OpenAI / Ollama | Quotas gratuits sans carte bancaire, réponses rapides et aucune contrainte matérielle locale. |
| **Embeddings** | `intfloat/multilingual-e5-small` | Embeddings via API | Modèle local gratuit, illimité et performant pour la recherche sémantique en français. |
| **Framework RAG** | LangChain | LlamaIndex / Aucun | Simplifie l'extraction PDF, le découpage en morceaux (*chunks*) et l'orchestration du pipeline RAG. |

## Architecture globale du pipeline

1. **Ingestion (Admin) :** Upload du PDF via Streamlit $\rightarrow$ extraction et découpage via LangChain $\rightarrow$ vectorisation avec `multilingual-e5-small` $\rightarrow$ stockage dans ChromaDB (vecteurs + page/nom du fichier) et SQLite (métadonnées).
2. **Question-Réponse (Utilisateur) :** Requête envoyée depuis Streamlit vers FastAPI $\rightarrow$ recherche des passages les plus proches dans ChromaDB $\rightarrow$ génération de la réponse par le LLM (Groq/Gemini) uniquement à partir du contexte fourni, accompagnée des sources exactes.