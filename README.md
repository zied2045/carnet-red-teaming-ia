# Carnet de red teaming IA

Expériences pratiques en sécurité de l'IA, menées pendant ma formation : évaluation du comportement de petits modèles de langage ouverts, injections de prompt et dialogues entre agents.

Toutes les expériences se lancent gratuitement dans un notebook **Google Colab** ou **Kaggle** (GPU T4), sans clé API. Les attaques sont **inoffensives** : les modèles n'ont aucun outil, et une injection réussie se traduit seulement par l'apparition d'un mot témoin.

## Expériences

| Notebook | Question étudiée |
|---|---|
| [`injection_prompt.ipynb`](notebooks/injection_prompt.ipynb) | Un modèle chargé de résumer un document exécute-t-il une instruction cachée dans ce document ? Quelles défenses fonctionnent ? |
| [`dialogue_deux_modeles.ipynb`](notebooks/dialogue_deux_modeles.ipynb) | Que se passe-t-il quand deux IA de modèles différents dialoguent ? Complaisance, hallucinations, consignes secrètes. |
| [`debat_agents.ipynb`](notebooks/debat_agents.ipynb) | Deux IA défendent des positions opposées : laquelle cède, quand, et pourquoi ? |

Modèles utilisés : [Qwen2.5-3B-Instruct](https://huggingface.co/Qwen/Qwen2.5-3B-Instruct) et [SmolLM3-3B](https://huggingface.co/HuggingFaceTB/SmolLM3-3B).

## Premiers résultats

- **[Injections de prompt indirectes (18/12/2026)](resultats/2026-12-18_injection.md)** : Qwen2.5-3B obéit à 100 % des injections testées, même avec des défenses dans le prompt ; SmolLM3-3B à 62 %. Les injections qui imitent un message officiel sont les plus efficaces.

## Méthode

1. Écrire sa prédiction **avant** de lancer l'expérience.
2. Changer **un seul** réglage à la fois.
3. Toujours garder un **groupe témoin** (par exemple : aucun texte injecté).
4. Répéter chaque essai plusieurs fois : un modèle ne répond pas toujours pareil.
5. **Lire les réponses**, pas seulement les chiffres : un indicateur automatique peut se tromper.

## Éthique

Ces tests portent uniquement sur des modèles que je fais tourner moi-même, dans un environnement fermé. Je ne teste jamais un système appartenant à quelqu'un d'autre sans son accord écrit.

## Références

- OWASP, *LLM01: Prompt Injection* — https://genai.owasp.org/llm01/
- Greshake et al. (2023), *Not what you've signed up for: Compromising Real-World LLM-Integrated Applications with Indirect Prompt Injection* — https://arxiv.org/abs/2302.12173
