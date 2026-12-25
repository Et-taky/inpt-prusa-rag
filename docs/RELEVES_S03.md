# Relevés · Séance 3

Équipe :
URL de l'application :

Passages notés `doc_id · location`. Pas de copie du texte des passages dans ce fichier.

## 1. Baseline locale

| Question                     | Méthode | k  | Passages (doc_id · location) | Citations justifiées ? |
| ---------------------------- | -------- | -- | ----------------------------- | ----------------------- |
| Acétone · plaque texturée | dense    | 5  |                               |                         |
|                              | bm25     | 5  |                               |                         |
|                              | hybride  | 5  |                               |                         |
| Première couche MK3S+       | dense    | 5  |                               |                         |
|                              | bm25     | 5  |                               |                         |
|                              | hybride  | 5  |                               |                         |
| Incident #5201               | dense    | 5  |                               |                         |
|                              | bm25     | 5  |                               |                         |
|                              | hybride  | 5  |                               |                         |
| (une des trois)              | hybride  | 1  |                               |                         |
|                              | hybride  | 10 |                               |                         |

Reformulation :

- Question 1 :
- Question de suivi :
- Requête recherchée :

## 2. Cloud contre local

| Question | Méthode | Mêmes passages qu'en local ? | Même premier passage ? |
| -------- | -------- | ----------------------------- | ----------------------- |
|          | dense    |                               |                         |
|          | bm25     |                               |                         |
|          | hybride  |                               |                         |

Pourquoi le dense diffère, en une phrase :

## 3. Smoke test du déploiement

| Vérification                            | OK ? | Remarque |
| ---------------------------------------- | ---- | -------- |
| Streamlit local arrêté, URL accessible |      |          |
| Dense, BM25, hybride                     |      |          |
| Deux onglets, deux historiques           |      |          |
| Sources et passages                      |      |          |
| Aucun secret visible                     |      |          |
| Navigation privée refusée              |      |          |
| Démarrage à froid (durée)             |      |          |

Latence perçue sur une question, à chaud :

## 4. Anomalies

| Scénario                                | Observation                                                       | Diagnostic                                                                                                                            |
| ---------------------------------------- | ----------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| « Bonjour, comment vas-tu ? »          | il informe qu'il n'a pas d'information                            | le comportement doit étre changer en sort que le modèle cherche la base de connaissance seulement si nécessaire avec system prompt |
| « Qui es-tu ? »                        | il dit qu'il a pas d'information                                  |                                                                                                                                       |
| SuperPINDA                               | bonne ressource                                                   |                                                                                                                                       |
| Incident #5201 : firmware et port série | la reformulation à diverger l'objectif de question d'utilisateur |                                                                                                                                       |
| Bambu Lab X1 Carbon                      | pas d'information trouvée                                        |                                                                                                                                       |
| Suivi ambigu                             |                                                                   |                                                                                                                                       |
| top-k = 1, 5, 10                         |                                                                   |                                                                                                                                       |
| Requêtes rapides                        |                                                                   |                                                                                                                                       |

Détail des trois anomalies retenues. Localisation : routage conversationnel, reformulation, retrieval, génération, latence ou quotas d'API.


| Scénario                      | Question à poser                                                                                                                                                                | Observation et diagnostic à retenir                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| ------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Salutation**           | « Bonjour, comment vas-tu ? »                                                                                                                                                  | **Observé**· L’assistant dit qu’il manque d’informations.**Routage conversationnel**· Le code envoie la salutation à la recherche documentaire comme une question technique. La décision de lancer la recherche se prend avant l’appel au modèle de réponse.                                                                                                                                                                                                                       |
| **Identité**            | « Qui es-tu ? »                                                                                                                                                                | **Observé**· L’assistant dit qu’il manque d’informations.**Routage conversationnel**· Une présentation courte de l’assistant devrait venir de sa configuration.                                                                                                                                                                                                                                                                                                                       |
| **SuperPINDA**           | « Quel est le rôle de la sonde SuperPINDA sur une Prusa MK3S+ lors du nivellement du plateau ? Cite ta source. »                                                              | **Observé**· Tu as obtenu une bonne source. Si l’extrait explique le rôle de la sonde et que la réponse lui est fidèle, écris **« Passage pertinent, réponse cohérente avec la source »** . Si le passage mentionne seulement la sonde sans expliquer son rôle, note **retrieval incomplet** .                                                                                                                                                                              |
| **Incident #5201**       | « D’après le journal OctoPrint de l’incident #5201, quel firmware l’imprimante a-t-elle annoncé et à quel port série OctoPrint s’est-il connecté ? Cite le journal. » | **Observé**· La reformulation a dévié selon ton relevé. Compare avec **Requête recherchée** . Si elle perd`#5201`, le firmware ou le port, c’est la **reformulation** . Si elle garde ces éléments mais que le journal manque dans les résultats, c’est le **retrieval** . Si le bon extrait apparaît et que la réponse donne une autre valeur, c’est la **génération** . Le journal indique**`3.14.1+8237_74a577bc0`**et **`/dev/ttyAMA0`** . |
| **Bambu Lab X1 Carbon**  | « D’après ta base de connaissances, quel est le volume d’impression de la Bambu Lab X1 Carbon ? »                                                                           | **Observé**· L’assistant dit qu’il n’a pas trouvé l’information. C’est une**abstention attendue**pour ce corpus centré sur Prusa et OctoPrint. L’anomalie serait de donner un volume précis sans passage qui le justifie. Ce serait un problème de **génération** .                                                                                                                                                                                                       |
| **Suivi ambigu**         | Dans la même conversation, pose d’abord « Que s’est-il passé dans l’incident OctoPrint #5201 ? », puis « Et quel port a-t-il utilisé ? »                               | Active **Reformuler les questions de suivi** . La requête recherchée devrait préciser qu’on cherche le port série utilisé par OctoPrint dans **l’incident #5201** . Si elle conserve « il » sans résoudre la référence ou bascule vers un autre incident, note **erreur de reformulation** .                                                                                                                                                                                |
| **`top-k = 1, 5, 10`** | Repose la question sur **le firmware et le port série de #5201** , une fois pour chaque valeur de`top-k`.                                                               | Garde**Hybride**et **Toutes** , avec une nouvelle conversation à chaque essai. Note les extraits, les deux valeurs données et les temps affichés. Si`k=1`ne fournit qu’une des deux informations et que`k=5`retrouve le passage manquant, note **couverture insuffisante du retrieval à`k=1`** . Si`k=10`ajoute surtout du temps ou des extraits peu pertinents, relève ce compromis.                                                                                     |
| **Requêtes rapides**    | Enchaîne six questions courtes sur le corpus, par exemple celles de la liste ci-dessous.                                                                                        | Note le numéro de la première requête lente ou en échec et le message exact. Une**`RateLimitError`**indique une limite API. Vérifie dans les logs quel service l’a renvoyée avant de l’attribuer à Groq ou à Pinecone. Si toutes les requêtes passent, indique**« Aucune erreur sur six requêtes »**et reporte les latences observées.                                                                                                                                             |

### Anomalie 1

- Requête :
- Configuration (méthode, top-k, filtre) :
- Passages récupérés :
- Réponse (résumé) :
- Élément qui localise la défaillance :
- Localisation :

### Anomalie 2

- Requête :
- Configuration (méthode, top-k, filtre) :
- Passages récupérés :
- Réponse (résumé) :
- Élément qui localise la défaillance :
- Localisation :

### Anomalie 3

- Requête :
- Configuration (méthode, top-k, filtre) :
- Passages récupérés :
- Réponse (résumé) :
- Élément qui localise la défaillance :
- Localisation :
