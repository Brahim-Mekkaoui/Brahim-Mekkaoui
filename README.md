# Brahim Mekkaoui

Étudiant en dernière année d'ingénierie, filière Ingénierie des Connaissances et Sciences de Données, à l'École des Sciences de l'Information (ESI, Rabat). À la recherche d'un stage de fin d'études (PFE) en data science ou machine learning.

*Final-year data science engineering student at ESI Rabat, looking for an end-of-studies internship in data science / ML.*

## Projets

| Projet | Question | Résultat | Outils |
|---|---|---|---|
| [Analyse boursière d'Apple](https://github.com/Brahim-Mekkaoui/cognitive-aapl) | Peut-on prévoir le rendement ou la volatilité d'Apple le lendemain ? | Le rendement, non (aucun modèle ne bat la moyenne historique, test de Diebold-Mariano p = 0,79) ; la volatilité, en partie | scikit-learn, LightGBM, GARCH, SHAP, Neo4j, OWL, Streamlit |
| [FlightFlow Intelligence](https://github.com/AbdeljalilDS/flightflow-intelligence) (projet d'équipe) | Prédire en temps réel si un vol aura plus de 15 min de retard | Chaîne complète CDC → Kafka → HDFS → Spark ML → streaming, 0 perte et 0 doublon à la reprise. Ma part : entraînement du pipeline v2, inférence streaming, EDA Spark | Debezium, Kafka, Spark, HDFS, MLflow, Docker |
| [Complications de l'infarctus](https://github.com/Brahim-Mekkaoui/Myocardial-Infaction-Complications) | Repérer à l'admission les patients à risque de complication | Random Forest : AUC 0,78 et rappel 0,79 sur le test, sans fuite de données ; application Streamlit | scikit-learn, XGBoost, Streamlit |
| [Prévision du tourisme au Maroc](https://github.com/Brahim-Mekkaoui/tourism-morocco-forecasting) (stage ESI / DEPF) | Les recherches Google aident-elles à prévoir les arrivées de touristes ? | SARIMA comparé à SARIMAX avec Google Trends réduit par ACP et PLS | statsmodels, pytrends, scikit-learn |
| Lésions de sclérose en plaques sur IRM (projet d'équipe, dépôt privé pour l'instant) | Classer, expliquer et segmenter les lésions, et tenir sur un autre hôpital | ResNet18 : AUC 0,96 en interne, 0,88 sur un centre externe ; U-Net Dice 0,41 / 0,24 | PyTorch, Grad-CAM, U-Net |
| [Assistant statistique HCP](https://github.com/Brahim-Mekkaoui/ChatBot-HCP) (stage HCP Agadir) | Interroger en langage naturel les publications statistiques régionales | Chatbot RAG sur documents Excel et PDF | ChromaDB, sentence-transformers, Groq, Streamlit |
| [Ouvertures d'échecs en graphe](https://github.com/Brahim-Mekkaoui/Chess-Memgraph) | Modéliser les ouvertures et leurs liens dans une base de graphes | 128 ouvertures, 946 liens de similarité, détection de l'ouverture depuis la position | Memgraph, Cypher, Flask |

## Compétences

- **Langages :** Python, SQL, Cypher
- **Machine learning :** scikit-learn, XGBoost, LightGBM, PyTorch, séries temporelles (SARIMA, GARCH), SHAP
- **Données et big data :** pandas, Spark, Kafka, HDFS, PostgreSQL, Neo4j, Memgraph
- **Mise en production :** Streamlit, Docker, MLflow, Git
