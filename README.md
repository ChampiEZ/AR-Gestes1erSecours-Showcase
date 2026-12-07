# AR-01 · Premiers Secours

Application web éducative qui apprend les **gestes de premiers secours** avec des mini-jeux en réalité augmentée : la webcam suit tes mains en temps réel et valide tes gestes.

🔗 **Démo : [ar-gestes1er-secours.vercel.app](https://ar-gestes1er-secours.vercel.app/)**

*Réalisé par AMMAR Adam & ABBAS Ali*

---

## Comment ça marche

Chaque mission se joue en deux temps : une **phase d'apprentissage** (slides illustrés), puis une **phase de jeu** où la webcam analyse tes gestes.

| # | Mission | Geste appris |
|---|---|---|
| 1 | Arrêt cardiaque | Compressions thoraciques (100–120 BPM) |
| 2 | Personne inconsciente | Position Latérale de Sécurité (PLS) |
| 3 | Brûlure | Refroidissement pendant 15 min |
| 4 | Situations multiples | Quiz sur les règles de sécurité de base |

---

## Points forts

- 🖐️ **Détection des mains en temps réel** avec [MediaPipe Hands](https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker)
- 🔒 **Aucune donnée envoyée** : tout tourne dans le navigateur, la progression est sauvegardée en `localStorage`
- 🪶 **Zéro framework, zéro bundler** : Vanilla JS, HTML et CSS

---

## Stack

HTML · CSS · JavaScript · MediaPipe Hands · MediaPipe Camera Utils · Vercel
