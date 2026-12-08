# HAI919I — Du RGPD aux user stories (application ShopNow)

Projet d'Ingénierie Dirigée par les Modèles (Master Informatique, parcours GL, Université de Montpellier).
Binôme : Yagmur AYDEMIR, Meriem BACHI.

À partir du modèle RGPD de l'application ShopNow (conforme à MM privacy), une transformation ATL produit
un backlog de user stories (conforme à MM user stories), puis une transformation modèle-vers-texte en OCL
produit sa version textuelle.

- Rapport : `HAI919I_ShopNow/rapport/Rapport IDM ShopNow final.pdf`
- Vidéo : https://youtu.be/G0u452Z77JY

## Contenu

| Dossier / fichier | Contenu | Question |
|---|---|---|
| `metamodels/privacy.ecore` | MM privacy, avec les invariants OCL C1 à C3 | Q1, Q2 |
| `metamodels/userstories.ecore` | MM user stories, avec ses contraintes de bonne formation | Q3 |
| `ocl/privacy.ocl`, `ocl/userstories.ocl` | Les mêmes contraintes en Complete OCL | Q2, Q3.b |
| `models/ShopNow.xmi` | Modèle M1 de l'application ShopNow | Q1 |
| `models/backlog_ShopNow_oracle.xmi` | Backlog écrit à la main (oracle) | Q4.b |
| `transformations/privacy2backlog.atl` | Transformation M2M en ATL | Q5.b |
| `models/backlog_ShopNow_genere.xmi` | Backlog produit par la transformation ATL | Q5.c |
| `ocl/backlog2text.ocl` | Transformation M2T (opérations OCL `toText()`) | Q6.c |
| `text/backlog_ShopNow.txt` | Texte du backlog produit | Q6.d |
| `rapport/` | Rapport final (PDF) et ses sources LaTeX | — |
| `extras/` | Notes manuscrites | — |

## Reproduire

Environnement : Eclipse Modeling Tools 2026-12, avec Eclipse OCL (« OCL Examples and Editors ») et ATL.

1. *File → Import → Existing Projects into Workspace*, sélectionner le dossier `HAI919I_ShopNow`.
2. **Validation (Q1 à Q4)** : ouvrir un `.xmi` avec *Sample Reflective Ecore Model Editor*,
   clic droit sur la racine → *Validate*.
3. **Transformation (Q5)** : le module est compilé avec ATL EMFTVM (`-- @atlcompiler emftvm`).
   Créer une configuration *ATL EMFTVM Transformation* :
   - Module : `privacy2backlog`, Path : `/HAI919I_ShopNow/transformations/`
   - Privacy : `platform:/resource/HAI919I_ShopNow/metamodels/privacy.ecore`
   - US : `platform:/resource/HAI919I_ShopNow/metamodels/userstories.ecore`
   - IN : `platform:/resource/HAI919I_ShopNow/models/ShopNow.xmi`
   - OUT : `platform:/resource/HAI919I_ShopNow/models/backlog_ShopNow_genere.xmi`

   Le fichier produit ne contient pas `xsi:schemaLocation` : l'ajouter à la racine
   (`http://www.example.org/userstories ../metamodels/userstories.ecore`) pour l'ouvrir dans l'éditeur réflexif.
