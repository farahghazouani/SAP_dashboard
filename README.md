<div align="center">

# 📊 SAP Performance Dashboard

### Des traces techniques SAP aux indicateurs lisibles

![Python](https://img.shields.io/badge/Python-4A1538?style=for-the-badge&logo=python&logoColor=white) ![Streamlit](https://img.shields.io/badge/Streamlit-D6457F?style=for-the-badge&logo=streamlit&logoColor=white) ![Statut](https://img.shields.io/badge/Statut-Prototype-8E2F63?style=for-the-badge)

**Stage en Data Science et dashboarding · Avaxia Group · 2025**

[🎯 Problématique](#-problématique) · [✨ Fonctionnalités](#-fonctionnalités) · [🖼️ Aperçu](#️-aperçu-du-prototype)

</div>

---
## 🎬 Démo

▶️ **[Voir la vidéo de démonstration]([https://drive.google.com/drive/folders/17iKCTK0Ij6lecqsiVWmdwQPxxTMCrAKW](https://drive.google.com/drive/folders/1S4ecnH7ThppZq0sWdn0PsGvIOw4IH3kX))**
## 🎯 Problématique

Un système SAP produit de nombreuses traces techniques, difficiles à interpréter telles quelles. Ce prototype les rassemble dans un tableau de bord pour répondre à trois questions :

- **Quand** le système est-il le plus chargé ?
- **Qu’est-ce qui** consomme le plus de ressources ?
- **Quels temps de réponse** sont anormaux ?

## 🔄 Démarche

```mermaid
flowchart LR
    A[Traces SAP] --> B[Indicateurs] --> C[Visualisations] --> D[Anomalies à analyser]
```

## ✨ Fonctionnalités

| Axe | Module | Question traitée |
|---|---|---|
| ⚙️ Ressources | Mémoire | Où la mémoire est-elle consommée ? |
| ⚙️ Ressources | Work processes | Comment se comportent les processus SAP ? |
| ⏱️ Charge | Statistiques horaires | À quelles heures la charge est-elle la plus forte ? |
| 🗄️ Base de données | Hitlist | Quels rapports coûtent le plus en temps et en appels ? |
| 🗄️ Base de données | Traces SQL | Quelles requêtes prennent le plus de temps ? |
| 👥 Usages | Transactions utilisateurs | Quels usages sollicitent le plus le système ? |
| 👥 Usages | Types d’utilisateurs | Comment se répartissent les comptes ? |
| 🚨 Surveillance | Détection d’anomalies | Quels temps de réponse dépassent le seuil ? |

## 🖼️ Aperçu du prototype

### 🚨 Détection d’anomalies

Un temps de réponse est signalé lorsqu’il dépasse le seuil **moyenne + k × écart-type**, où `k` est réglable par l’utilisateur.

![Réglage du seuil](seuil-anomalies.png)

![Anomalies mises en évidence](detection-anomalies.png)

### ⏱️ Charge du système

**Appels physiques par tranche horaire**

![Appels physiques par tranche horaire](statistiques-horaires.png)

**Tranches horaires les plus chargées**

![Tranches horaires les plus chargées](charge-io.png)

## 🔒 Confidentialité

Les données et le code source appartiennent à l’entreprise. Cette page présente des aperçus du prototype, sans nom d’utilisateur.

---

<div align="center">

**Farah Ghazouani** · [GitHub](https://github.com/farahghazouani) · [LinkedIn](https://www.linkedin.com/in/farah-ghazouani/)

</div>
