---
titre: 'RAG : une IA locale sur votre base de connaissances'
date: 2026-11-30T01:00:00.000Z
dateCreation: 2026-12-02T09:00:00.000Z
couverture: /uploads/articles/rag-ia-locale-base-connaissances.jpg
extrait: 'Comment faire répondre un LLM à partir de vos propres documents, sans réentraînement et sans que vos données quittent votre infrastructure ? Retour sur notre présentation interne consacrée au RAG dans une stack Java : ingestion, chunking, pipeline Spring AI, masquage des données sensibles et LLM en local avec Ollama.'
auteur: content/auteurs/omar-b.json
tempsLecture: 7 min de lecture
tags:
  - IA
  - RAG
  - Spring AI
  - Technos
statut: Publié
faq:
  - question: Qu'est-ce que le RAG (Retrieval-Augmented Generation) ?
    reponse: 'Le RAG consiste à fournir à un LLM, au moment de la question, les informations dont il a besoin pour y répondre. Les données de l''entreprise sont découpées et indexées au préalable. À chaque requête, un moteur de recherche retrouve les passages les plus pertinents et les ajoute au prompt. Le modèle répond à partir de ces sources, sans réentraînement.'
  - question: 'Envoyer tous ses documents dans le prompt, est-ce du RAG ?'
    reponse: 'Non. Le RAG ne transmet que les passages utiles à la question. Envoyer toute la base à chaque requête sature la fenêtre de contexte, ralentit les réponses, coûte cher et noie l''information utile, ce qui favorise les hallucinations.'
  - question: Comment bien découper ses documents (chunking) ?
    reponse: 'Respecter la structure du document (sections, sous-sections, tableaux, figures) et enrichir chaque chunk de métadonnées donne en général de meilleurs résultats qu''un découpage à taille fixe. Le bon choix dépend de vos documents : à tester sur vos propres données.'
  - question: Peut-on faire du RAG sans envoyer ses données dans le cloud ?
    reponse: 'Oui. Avec Ollama, le modèle de chat et le modèle d''embedding tournent sur vos propres serveurs. Si le LLM reste dans le cloud, un DocumentPostProcessor Spring AI peut masquer les données sensibles (nom, numéro de sécurité sociale, IBAN) avant l''envoi du prompt.'
  - question: Quelle différence entre RAG et Agentic RAG ?
    reponse: 'Dans un RAG classique, la recherche est une étape fixe du pipeline. Dans un Agentic RAG, le LLM orchestre : il décide s''il doit chercher, où (documents, base de données, API) et combien de fois avant de répondre.'
seo:
  titre: 'RAG en Java : Spring AI, Ollama et Qdrant en local'
  description: 'Le RAG expliqué pas à pas : semantic search, ingestion, chunking, RetrievalAugmentationAdvisor de Spring AI, masquage des données sensibles et LLM en local avec Ollama et Qdrant.'
---

## 🤔 Et si votre IA s'appuyait sur votre base de connaissances ?

Lors de notre mercredi technique du 18 novembre, nous avons rappelé comment le RAG permet de faire répondre un LLM à partir des données de l'entreprise, quelle que soit leur forme (documents internes, GED, Confluence, SharePoint, bases relationnelles, etc.), sans réentraîner le modèle et sans que ces données ne quittent son infrastructure.

Un LLM généraliste, aussi performant soit-il, ne connaît rien de ce qui est propre à votre entreprise : ni votre convention collective, ni vos accords internes, ni vos données métier. Sans accès à ces informations, il répond au mieux de façon générique, au pire il invente. Le RAG comble ce manque en lui fournissant, au moment de la question, le contexte dont il a besoin.

## 🚫 Ce qui n'est pas du RAG

Premier réflexe quand on veut qu'un LLM « connaisse » ses documents : tout lui envoyer dans le prompt. Prenons deux cas de figure parmi d'autres :

|                     | Cas 1 · Tâche globale                                             | Cas 2 · Question ciblée                                                 |
| ------------------- | ----------------------------------------------------------------- | ----------------------------------------------------------------------- |
| **Le prompt**       | « Résume ces N rapports trimestriels et donne-moi 5 points clés » | « Quel est l'état actuel de l'économie ? »                              |
| **Ce qu'on envoie** | La question + les N rapports                                      | La question + le wiki, un budget Excel… et 2 000 documents              |
| **Verdict**         | Logique : la tâche porte sur tous les documents                   | Fenêtre de contexte saturée, lent, coûteux, gros risque d'hallucination |
| **Est-ce du RAG ?** | Non : on n'extrait pas les passages utiles                        | Non, et c'est précisément le cas où il en faudrait un                   |

Dans les deux cas, se pose en plus une question de **confidentialité** : tous les documents partent vers le modèle, qu'ils soient utiles à la réponse ou non.

> **Le RAG, c'est quoi alors ?** Le RAG (Retrieval-Augmented Generation) consiste à fournir à un LLM, au moment de la question, les informations dont il a besoin pour y répondre. Les données de l'entreprise sont découpées et indexées au préalable. À chaque requête, un moteur de recherche retrouve les passages les plus pertinents et les ajoute au prompt. Le modèle génère alors une réponse fondée sur ces sources, sans avoir été réentraîné.

## 🔁 Le RAG, étape par étape

Le nom résume le workflow : **Retrieval, Augmented, Generation**. Mais avant tout, il y a une étape préalable : l'**ingestion**.

* **Ingestion (en amont)** : la base de connaissances (PDF, wiki, Excel, PostgreSQL…) est découpée en *chunks*, vectorisée par un *embedding model* et stockée dans un *Vector Store*.

Prenons ensuite le prompt de l'utilisateur : « Combien de jours de congés par an ? »

* **R · Retrieval** : le prompt ou la question est vectorisée à son tour, puis comparée aux chunks indexés. On récupère les *top-k* plus proches, avec leurs métadonnées.
* **A · Augmented** : ces chunks sont injectés dans le prompt comme contexte.
* **G · Generation** : le LLM rédige la réponse à partir de ce contexte, renvoyée avec ses sources.

Une *RAG App* orchestre l'ensemble. Et à aucun moment le modèle n'est réentraîné : il s'appuie simplement sur vos données.

## 🔍 Chercher par mots… ou par sens

La **recherche sémantique** est la forme de retrieval la plus répandue dans le RAG : on cherche par sens, pas par mots-clés. Là où un `LIKE '%congés%'` passe à côté d'un chunk qui parle de « vacances », la recherche sémantique compare les *embeddings* de la question et des chunks, et retrouve les passages proches par le sens.

Avec Spring AI, une recherche sémantique s'écrit ainsi :

```java
vectorStore.similaritySearch(
    SearchRequest.builder()
        .query("Combien de jours de congés par an ?")
        .topK(3)
        .similarityThreshold(0.7)
        .build());
```

Voici les chunks retournés, avec leur score de similarité :

| Chunk                                                               |  Score |
| ------------------------------------------------------------------- | :----: |
| « 25 jours de congés payés par an » (`accord-conges-2026.pdf`)      | 0,91 ✅ |
| « Les vacances se posent dans l'outil RH » (`guide-salarie.docx`)   | 0,72 ✅ |
| « Le parking est réservé au personnel » (`reglement-interieur.pdf`) | 0,12 ❌ |

Le chunk sur les « vacances » remonte sans contenir le mot « congés » : la recherche sémantique **comprend que les deux parlent de la même chose**. L'utilisateur peut ainsi poser sa question avec ses propres mots.

### Au-delà du texte : le RAG multimodal

Les données de l'entreprise ne sont pas que textuelles. Le RAG multimodal étend le même principe aux autres formats :

* **Image** : un modèle d'embedding multimodal (type CLIP) sait vectoriser à la fois du texte et des images. On peut donc retrouver une image à partir d'une question écrite, puis la transmettre à un LLM capable de lire les images pour qu'il réponde.
* **Audio** : transcrit par un modèle *Speech-to-Text* (type Whisper), puis traité comme du texte, avec un *timestamp* par passage.
* **Vidéo** : on transcrit le son et on extrait des images clés. Chaque extrait garde son *timestamp*, pour retrouver le bon passage de la vidéo.

## ✂️ Stratégies de chunking

Dans la plupart des projets RAG, le chunking est un facteur important qui pèse sur la qualité des réponses. Une bonne stratégie de découpage, associée à des métadonnées bien construites, améliore nettement la pertinence des résultats.

C'est aussi là qu'un pipeline maîtrisé en interne fait la différence. Quand on connaît ses données et son métier, on anticipe mieux les questions des utilisateurs, et on peut adapter le découpage en conséquence : convertir les PDF en Markdown, découper par sections et sous-sections, traiter à part les tableaux et les figures tout en les reliant à leur section d'origine. La hiérarchie du document est ainsi préservée.

Il existe aujourd'hui des outils de retrieval clés en main. Mais le temps investi dans la préparation des documents reste un levier essentiel de la qualité d'un projet RAG.

## 🧩 Le RAG avec Spring AI

Pour une autre approche en Java, voir aussi notre article [LangChain4j : intégrer l'IA dans vos applications Java](/blog/langchain4j-integrer-l-ia-dans-vos-applications-java).

Spring AI propose un Advisor dédié au RAG : le `RetrievalAugmentationAdvisor` (module `spring-ai-rag`). Son architecture modulaire permet de personnaliser chaque étape du pipeline. Ici, on ajoute par exemple une étape de post-traitement qui masque les données personnelles (nom, numéro de sécurité sociale, IBAN…) avant leur envoi au LLM :

```java
DocumentPostProcessor processor = (query, docs) -> docs.stream()
        .map(doc -> doc.mutate().text(maskSensitiveData(doc.getText())).build())
        .toList();

Advisor ragAdvisor = RetrievalAugmentationAdvisor.builder()
        .documentRetriever(VectorStoreDocumentRetriever.builder()
                .vectorStore(vectorStore)
                .similarityThreshold(0.50)
                .build())
        .documentPostProcessors(processor)
        .build();

String answer = chatClient.prompt()
        .advisors(ragAdvisor)
        .user("Combien de congés me reste-t-il ?")
        .call()
        .content();
```

## 💻 Le RAG en local

Il est également possible de faire tourner les modèles en local, sans qu'aucune donnée ne sorte de l'entreprise. Les avantages :

* **Confidentialité** : les prompts sensibles ne quittent jamais votre infrastructure ;
* **Coût** : pas de facturation au token, ni en développement ni en test ;
* **Autonomie** : on peut coder et faire une démo sans connexion internet ;
* **Itération rapide** : avec Ollama, changer de modèle se résume à un `ollama pull` et une ligne de configuration.

Et ce choix n'est pas définitif : Spring AI découple le code applicatif du fournisseur de modèle. Local (Ollama) ou cloud (OpenAI, Anthropic, Mistral…), on bascule en changeant une dépendance et la configuration, et le code métier reste intact.

## 🎬 La démo

Pour illustrer tout cela, nous avons présenté une démo : un assistant qui répond aux questions des salariés à partir des documents internes de l'entreprise, entièrement en local. Elle repose sur quatre composants :

| Composant                     | Rôle                                                                                                                                                                                            |
| ----------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Frontend**                  | Interroge le backend en HTTP et affiche la réponse en streaming (SSE). Le composant `MessageScroller` (shadcn) suit la réponse token par token.                                                 |
| **Backend · Spring AI**       | `ChatClient`, `ChatMemory` et `VectorStore`. Démarre les conteneurs Docker via `compose.yaml`.                                                                                                  |
| **Ollama** (conteneur Docker) | Héberge le **chat model**, qui génère la réponse, et l'**embedding model**, qui transforme le texte en vecteurs. Gère les modèles depuis la bibliothèque ollama.com (llama3.2, qwen3, gemma3…). |
| **Qdrant** (conteneur Docker) | Stocke les chunks et leurs vecteurs, et renvoie les top-k chunks lors de la recherche.                                                                                                          |

## 🤖 RAG ou Agentic RAG ?

Dans un RAG classique, la recherche est une étape fixe du pipeline : la question déclenche une recherche, et le LLM rédige la réponse à partir des résultats.

Dans un **Agentic RAG**, le LLM devient l'orchestrateur : il décide lui-même s'il doit chercher, reformule sa requête, interroge une BDD ou une API, et enchaîne plusieurs étapes si nécessaire avant de répondre. La recherche n'est plus une étape imposée, mais un outil parmi d'autres.

## 💡 Ce qu'il faut retenir

Le RAG ne rend pas le LLM plus intelligent, il le rend mieux informé : on lui donne les bons passages au bon moment, sans le réentraîner.

* **Vos données d'abord** : une base propre, versionnée et bien découpée compte plus que le choix du modèle.
* **Le sens plutôt que les mots** : la recherche sémantique comprend « vacances » quand on cherche « congés », et s'étend aux images, à l'audio et à la vidéo.
* **Spring AI** : un pipeline modulaire, du local au cloud, sans toucher au code métier.
* **La confidentialité** : on masque les données sensibles, ou on garde tout en local.
* **L'étape suivante, l'Agentic RAG** : le LLM ne se contente plus de lire les résultats, il décide lui-même où et quand chercher.

Vous envisagez de mettre en place un RAG sur vos propres données ? N'hésitez pas à venir échanger avec nous !
