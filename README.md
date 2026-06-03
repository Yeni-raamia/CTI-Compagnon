![CTI-Compagnon](banner-nocturne.png)

# CTI-Compagnon

> *« Le renseignement cyber, rendu lisible. »*

**CTI-Compagnon** est un magazine de renseignement sur les cybermenaces. Chaque numéro décode un vrai rapport public — CERT, éditeur de sécurité, agence nationale — et le transforme en une **fiche de renseignement** lisible, à la fois pour les décideurs et pour les analystes des centres opérationnels de sécurité (SOC).

Le pari de la collection : la **CTI** *(Cyber Threat Intelligence)* est trop souvent enfermée dans un jargon impénétrable. Or comprendre une menace est un préalable à la décision — qu'on dirige une administration ou qu'on en surveille les réseaux. CTI-Compagnon cherche à rendre cette compréhension possible, sans diluer la rigueur.

---

## Le format — la fiche à trois étages

Chaque numéro est structuré en **trois niveaux de lecture**, qu'on parcourt comme on descend dans une mine :

| Étage | Public | Contenu |
|---|---|---|
| **1 — La synthèse** | Décideurs | L'essentiel en une page, les enjeux, **trois décisions** que la fiche appelle. |
| **2 — Le décryptage** | Le pont — décideurs curieux et analystes | L'attaque racontée en **cinq temps**, avec son schéma. |
| **3 — La salle des machines** | Analystes SOC | TTP cartographiés **MITRE ATT&CK**, indicateurs de compromission, pistes de détection. |

À côté de la fiche principale, chaque numéro contient des **rubriques récurrentes** :

- **B.A.-BA du renseignement** — une notion fondamentale de CTI, expliquée et illustrée par l'affaire du numéro.
- **Décrypte-moi ça** — une énigme, dont la réponse est imprimée à l'envers en bas de page.
- **Le saviez-vous ?** — une anecdote ou un concept que l'affaire éclaire.
- **Boîte à outils** — un outil ou une méthode actionnable pour les défenseurs.
- **Glossaire express** — les termes techniques du numéro, définis simplement.

La mascotte du magazine, **un fennec éclaireur**, accompagne le lecteur tout au long de la fiche — il traduit pour le décideur, souffle un réflexe à l'analyste, et lance les énigmes.

Le format de publication : **A4, 7 pages, en PDF** (polices intégrées, aucune dépendance externe).

---

## Les numéros publiés

Six fiches publiées à ce jour, couvrant un large spectre de menaces — de l'espionnage d'État à la destruction d'infrastructure critique.

> 💡 **Astuce de lecture** — Le visualiseur PDF de GitHub est parfois capricieux : certains fichiers s'affichent dans le navigateur, d'autres restent vides. Si une fiche ne s'ouvre pas correctement, utilisez le bouton **« Download »** (ou **« View raw »**) en haut à droite du fichier — vous récupérerez le PDF en local, dans la qualité exacte de la maquette.

### N°001 — Le dragon entre par la porte d'à côté

**Sharp Dragon contre les administrations africaines** · *Mai 2026*

Un groupe d'espionnage lié à l'État chinois ne force aucune porte : il prend le contrôle de la boîte mail officielle d'un ministère déjà compromis, puis écrit, depuis cette adresse parfaitement légitime, à la cible suivante. La confiance inter-administrations devient le vecteur d'attaque.

- **Source primaire :** Check Point Research (mai 2024)
- **B.A.-BA :** les trois niveaux de la CTI (stratégique, opérationnel, tactique)
- **Énigme :** « le faux ami » — démasquer un domaine sosie
- 📄 [Fiche PDF](fiches/CTI-Compagnon-n001-Sharp-Dragon.pdf)

### N°002 — Rançon sur ordonnance

**Le rançongiciel Qilin contre les services publics** · *Mai 2026*

Quand le groupe Qilin loue son rançongiciel à des « affiliés », c'est tout le service public qui devient cible — l'attaque sur Synnovis en 2024 a paralysé les analyses médicales de plusieurs hôpitaux de Londres. La fiche détaille la double extorsion et démonte le mécanisme.

- **Sources :** CISA/FBI, CIS/MS-ISAC, MyCERT
- **B.A.-BA :** le Diamond Model (les quatre sommets d'une intrusion)
- **Énigme :** « la note qui ment »
- **Boîte à outils :** la règle 3-2-1 de la sauvegarde
- 📄 [Fiche PDF](fiches/CTI-Compagnon-n002-Qilin.pdf)

### N°003 — Le visiteur qui restait dans l'ombre

**APT41 contre les services informatiques d'une administration africaine** · *Mai 2026*

Un espion patient, pas un vandale. L'attaquant entre par un serveur web exposé, vole des identifiants par vidage de registre, et détourne un serveur SharePoint interne en relais de commande. Le détail qui change tout : sur les hôtes non supervisés, le vol réussit ; sur les hôtes supervisés, il est bloqué.

- **Source primaire :** Kaspersky / Securelist (juillet 2025)
- **B.A.-BA :** la Cyber Kill Chain (les sept maillons d'une attaque)
- **Énigme :** « le sosie » — la lecture d'un nom de domaine
- **Boîte à outils :** le principe du moindre privilège
- 📄 [Fiche PDF](fiches/CTI-Compagnon-n003-APT41.pdf)

### N°004 — L'espion dans la photo

**LANDFALL, logiciel espion zéro-clic sur Samsung Galaxy** · *Mai 2026*

Une simple image piégée reçue par messagerie suffit. Le téléphone la traite pour l'afficher — et exécute le code de l'attaquant. Le micro, l'appareil photo, la position, les contacts deviennent accessibles à distance. La victime n'a rien à faire : la défense ne peut pas reposer sur sa seule vigilance.

- **Source primaire :** Palo Alto Networks / Unit 42 (novembre 2025)
- **B.A.-BA :** le cycle du renseignement (orientation, recueil, traitement, analyse, diffusion)
- **Énigme :** « le poids qui trahit »
- **Boîte à outils :** l'hygiène mobile du cadre exposé
- 📄 [Fiche PDF](fiches/CTI-Compagnon-n004-LANDFALL.pdf)

### N°005 — Le panneau qui ment

**APT28 / FrostArmada — détournement de routeurs et DNS** · *Mai 2026*

Entre les serveurs et Internet, il y a un objet qu'on oublie : le routeur. APT28 — l'unité 26165 du GRU russe — en a fait son terrain de jeu, compromettant plus de 18 000 équipements pour détourner le trafic et voler les identifiants Microsoft 365 de ministères. La cible finale : les clés des communications officielles.

- **Sources :** Lumen / Black Lotus Labs, Microsoft Threat Intelligence, FBI / NCSC
- **B.A.-BA :** le code de l'Amirauté (noter séparément la source et l'information)
- **Énigme :** « la lettre et le chiffre »
- **Boîte à outils :** la check-list du routeur sain (les cinq gestes du FBI)
- 📄 [Fiche PDF](fiches/CTI-Compagnon-n005-APT28-FrostArmada.pdf)

### N°006 — Quand le cyber touche le réel

**L'attaque de décembre 2025 contre le réseau électrique polonais** · *Mai 2026*

La frontière entre cyber et physique tombe. Le 29 décembre 2025, une attaque coordonnée touche une trentaine de sites éoliens et solaires, une centrale de cogénération et une entreprise industrielle. Des automates sont endommagés, des postes électriques perdent toute communication avec leur opérateur. Le courant n'a jamais été coupé — et pourtant l'attaque a réussi.

- **Sources :** CERT Polska (rapport-source, janvier 2026), Dragos, ESET, CISA
- **B.A.-BA :** la pyramide de la douleur (la hiérarchie des indicateurs)
- **Énigme :** « ce qui fait le plus mal »
- **Boîte à outils :** les cinq priorités de défense OT
- 📄 [Fiche PDF](fiches/CTI-Compagnon-n006-Pologne-OT.pdf)

---

## Méthode éditoriale

Chaque numéro suit un processus contrôlé :

1. **Choix de l'affaire** — une vraie campagne, documentée publiquement.
2. **Recherche des rapports primaires** — au moins une source de premier ordre (CERT national, éditeur de sécurité reconnu, agence gouvernementale).
3. **Rédaction étagée** — l'étage 1 d'abord (la synthèse), validé avant de descendre. Puis les étages 2 et 3. Puis les rubriques.
4. **Maquette et production** — rendu PDF A4, vérification visuelle.

Les sources sont systématiquement citées dans le dos de chaque fiche. L'attribution d'une attaque, quand elle existe, est toujours signalée avec son niveau de confiance — un principe directement issu du B.A.-BA n°005 sur le code de l'Amirauté.

---

## Licence

Les contenus de ce dépôt — fiches CTI-Compagnon et tout matériel éditorial associé — sont diffusés sous licence **Creative Commons Attribution – Pas d'usage commercial 4.0 International** (CC BY-NC 4.0).

Vous êtes libre de **partager** (copier, redistribuer) et d'**adapter** (modifier, traduire, transformer) les fiches, à condition de **créditer l'auteur** et de ne pas en faire un **usage commercial**. Le texte intégral de la licence est disponible sur [creativecommons.org/licenses/by-nc/4.0/deed.fr](https://creativecommons.org/licenses/by-nc/4.0/deed.fr).

---

## Conception et rédaction

**DOUKAKAS Yeni**

Pour tout retour, suggestion ou proposition d'affaire à décoder, l'auteur est joignable sur LinkedIn.

---

*CTI-Compagnon — magazine de renseignement sur les cybermenaces.*
*🦊 Le fennec garde l'œil ouvert.*
