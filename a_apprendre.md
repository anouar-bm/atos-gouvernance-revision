# À apprendre : RGPD, Privacy by Design et IA responsable

**Examen : jeudi 17 décembre 2026. Format : QCM uniquement (confirmé le 15/12).**

Références : `P·30` = PDF Privacy by Design, page 30. `IA·39` = PDF IA responsable, page 39. Ce sont les pages du lecteur PDF, pas les numéros imprimés.

Priorité : ★★★ à savoir par cœur · ★★ à comprendre · ★ à survoler.

---

## 0. À lire en premier : les 10 priorités

Si tu manques de temps, apprends seulement ces points.

1. **Donnée personnelle** : elle identifie une personne **physique**, directement ou par recoupement.
2. **Six règles** : finalité, base légale, minimisation, durée, sécurité, accountability.
3. **Violation** : documenter, puis CNIL sous **72 h** si risque, puis informer les personnes si risque élevé.
4. **Transferts hors UE** : une garantie est nécessaire. États-Unis = **DPF** seulement. Attention au **CLOUD Act**.
5. **Privacy by Design** : cadrer, cartographier, intégrer les mesures.
6. **Amendes RGPD** : 10 M€ ou 2 %, 20 M€ ou 4 %.
7. **Apprentissage** : supervisé, non supervisé, par renforcement, auto-supervisé (GPT).
8. **AI Act, niveaux** : inacceptable, élevé (recrutement), limité (chatbot), minimal.
9. **AI Act, dates et amendes** : interdictions 02/2025, annexe III **12/2027**, annexe I **08/2028**, 35 M€ ou 7 %.
10. **Rôles** : le fournisseur développe, le déployeur utilise. L'humain garde le contrôle.

## 1. Plan de révision

- [ ] **Sam. 12** : vidéo, puis parties 3 et 4 (RGPD).
- [ ] **Dim. 13** : partie 5 (Privacy by Design), CADP, sanctions.
- [ ] **Lun. 14** : parties 6 et 7 (IA, AI Act). Réciter les dates et les amendes.
- [ ] **Mar. 15** : partie 7 bis (CLOUD Act) et son quiz, puis commencer le QCM de la partie 8.
- [ ] **Mer. 16** : QCM de la partie 8, réponses cachées. Revoir seulement les erreurs.
- [ ] **Jeu. 17** : relire les parties 2 et 9. Rien de nouveau.

## 2. Les chiffres ★★★

| Chiffre | Sens | Réf. |
|---|---|---|
| **25 mai 2018** | RGPD directement applicable | P·7 |
| **72 h** | Notifier une violation à la CNIL, s'il y a un risque | P·31 |
| **1 mois** (+ 2 mois si complexe) | Répondre à une demande de droit | P·32 |
| **8 jours** | Répondre pour des données de santé | P·32 |
| **13 mois** | Durée maximale des cookies | P·34 |
| **10 M€ ou 2 %** | Manquement Privacy by Design, by Default, AIPD | P·58 |
| **20 M€ ou 4 %** | Manquement aux droits des personnes | P·58 |
| **300 000 € et 5 ans** | Sanction pénale (amende × 5 pour une personne morale) | P·58 |
| **35 M€ ou 7 %** | AI Act : pratique interdite | IA·42 |
| **15 M€ ou 3 %** | AI Act : autres manquements | IA·42 |
| **7,5 M€ ou 1 %** | AI Act : informations inexactes | IA·42 |

Le pourcentage porte toujours sur le **chiffre d'affaires annuel mondial**.

## 3. RGPD : les notions ★★★

**Le RGPD est aussi une opportunité : 4 avantages** (P·8) ★★. Les explications et les exemples sont hors slides.

| Avantage | En simple | Exemple |
|---|---|---|
| **Économique** | Des données triées coûtent moins cher et font gagner du temps | Supprimer les vieux fichiers clients |
| **Organisationnel** | On sait qui gère quelles données, et pourquoi | Registre des traitements, DPO |
| **Technique** | Outils plus sécurisés et **modernisés** | Chiffrer les données, remplacer un vieux logiciel |
| **Stratégique** | Des données fiables aident à mieux décider | Une base clients à jour |

Hors slides, la CNIL cite aussi la confiance des clients, l'image et les appels d'offres gagnés : [étude DPO](https://www.cnil.fr/fr/quels-benefices-economiques-du-dpo-en-entreprise) · [premiers retours](https://linc.cnil.fr/les-benefices-du-rgpd-pour-les-entreprises-premiers-retours).

**Donnée personnelle** (P·12 à 14) : toute information sur une personne **physique** identifiée ou identifiable, directement ou par recoupement.

| Oui | Non |
|---|---|
| prenom.nom@entreprise.com | SIRET et chiffre d'affaires d'une entreprise |
| Adresse IP | Donnée anonymisée (irréversible) |
| Enregistrement de la voix | « Rex » seul (mais oui si relié à sa propriétaire) |

**Données sensibles** (P·16) : origine raciale ou ethnique, opinions politiques, religion ou philosophie, syndicat, génétique, biométrie, santé, vie sexuelle. Le cours y ajoute les condamnations pénales. Le numéro de sécurité sociale et les données financières ne sont pas « sensibles », mais ils sont encadrés.

Sensible = touche à l'intimité ou aux convictions, avec un risque de discrimination. Traitement **interdit en principe**, sauf exceptions comme le consentement explicite (hors slides, [RGPD, article 9](https://www.cnil.fr/fr/reglement-europeen-protection-donnees/chapitre2)).

**Traitement** (P·48) : toute opération sur des données, automatisée ou non. Consulter ou effacer est un traitement.

**Champ d'application** (P·18 à 20) :
- Matériel : traitement + données d'une personne physique + cadre professionnel. Un usage personnel ou domestique est exclu.
- Territorial : l'entreprise est établie dans l'UE (même si les serveurs sont ailleurs), **ou** elle vise des personnes dans l'UE (vente ou suivi du comportement).

**Responsable ou sous-traitant** (P·49 à 52) :
- Le **responsable de traitement** détermine les **finalités et les moyens**.
- Le **sous-traitant** agit **pour le compte** du responsable, selon un contrat (**article 28**).
- Atos peut être l'un ou l'autre, selon le traitement.

## 4. RGPD : un traitement conforme ★★★

1. **Finalité** précise, légale, légitime. Pas de réutilisation pour un autre but sans vérifier la compatibilité (P·23, 24).
2. **Base légale**, une parmi six : contrat, obligation légale, consentement, intérêt légitime, mission d'intérêt public, intérêts vitaux (P·26).
3. **Minimisation** : pertinence, adéquation, proportionnalité. Ni trop, ni trop tôt, ni trop longtemps (P·27).
4. **Conservation limitée** : ensuite effacer, archiver ou anonymiser. Le RGPD ne fixe **pas** de durée maximale (P·28).
5. **Sécurité adaptée** : mesures techniques (chiffrement, accès, sauvegardes, logs, audits) et organisationnelles (formation, procédures, clauses) (P·29).
6. **Accountability** : pouvoir **démontrer** sa conformité : registre, AIPD, politiques, preuves de consentement (P·22).

**Les 6 bases légales** (P·26) ★★★. Les questions et les exemples sont hors slides.

| Base légale | La question à se poser | Exemple |
|---|---|---|
| **Contrat** | En ai-je besoin pour fournir le service demandé ? | l'adresse pour livrer une commande, un compte client |
| **Obligation légale** | Une loi m'y oblige-t-elle ? | déclarer les salaires |
| **Consentement** | La personne a-t-elle dit oui librement ? | newsletter publicitaire, géolocalisation |
| **Intérêt légitime** | Ai-je un intérêt raisonnable, sans nuire aux droits de la personne ? | lutter contre la fraude, bloquer les pirates, statistiques de service |
| **Mission d'intérêt public** | Est-ce une mission de service public ? | une université gère les inscriptions, un hôpital public soigne |
| **Intérêts vitaux** | Une vie est-elle en danger ? | donner le groupe sanguin d'un patient inconscient |

- **Intérêt légitime** : l'entreprise en a besoin pour elle-même. **Mission d'intérêt public** : la population en a besoin, et un texte le prévoit.
- Piège : regarder le **but**, pas la relation. Banque + virement = contrat. Banque + fraude = **intérêt légitime**.

**Les 8 outils pour prouver sa conformité** (P·22) ★★. Chaque choix doit être **justifié, documenté et traçable**. Les explications et les groupes sont hors slides.

| Groupe | Outil | C'est quoi ? | Ce que ça prouve |
|---|---|---|---|
| Documenter | **Registre de traitement** | la liste des traitements : but, données, durée, destinataires | l'entreprise sait ce qu'elle fait des données |
| Documenter | **Analyse d'impact (AIPD)** | une étude des risques, avant un traitement à risque élevé | les risques sont évalués et réduits |
| Documenter | **Politique et procédure** | les règles écrites, par exemple en cas de fuite | chacun sait comment agir |
| Documenter | **Preuve du consentement** | une trace : qui a dit oui, quand et à quoi | la personne a vraiment accepté |
| Sécuriser | **Plan de sécurité** | les mesures prévues : chiffrement, sauvegardes | la protection est organisée |
| Sécuriser | **Gestion des habilitations** | qui a accès à quoi | seules les bonnes personnes voient les données |
| Sécuriser | **Tests de vulnérabilité** | la recherche de failles dans les outils | la sécurité est vérifiée |
| Former | **Suivi de formation RGPD** | la liste des salariés formés, avec les dates | le personnel connaît les règles |

Piège : c'est le **responsable du traitement** qui doit prouver. L'AIPD est obligatoire seulement si le risque est élevé.

**Violation de données** (P·30, 31) = incident de sécurité **+** données personnelles compromises.

| | Aucun risque | Risque | Risque élevé |
|---|:-:|:-:|:-:|
| Documentation interne | ✓ | ✓ | ✓ |
| CNIL sous 72 h | | ✓ | ✓ |
| Informer les personnes | | | ✓ |

**Droits** (P·32) : accès, rectification, suppression, opposition, limitation, portabilité. Les explications et les exemples sont hors slides.

| Droit | En simple | Exemple |
|---|---|---|
| **Accès** | Savoir quelles données on a sur moi | Recevoir une copie de mon profil |
| **Rectification** | Corriger une erreur | Changer une mauvaise date de naissance |
| **Suppression** | Faire effacer mes données (droit à l’oubli) | Je quitte une appli, mon compte est effacé |
| **Opposition** | Refuser un usage de mes données | Ne plus recevoir de publicité |
| **Limitation** | Geler mes données, sans les effacer | Le temps de vérifier une erreur |
| **Portabilité** | Récupérer mes données dans un fichier réutilisable | Emporter mes playlists vers un autre service |

Piège : accès = savoir, portabilité = emporter, limitation = geler, suppression = effacer.

Hors slides, la portabilité vaut seulement pour un traitement automatisé, fondé sur le consentement ou un contrat : [CNIL](https://www.cnil.fr/fr/comprendre-mes-droits/le-droit-la-portabilite-obtenir-et-reutiliser-une-copie-de-vos-donnees) · [RGPD, articles 15 à 21](https://www.cnil.fr/fr/reglement-europeen-protection-donnees/chapitre3).

**Consentement valide** (P·35) : **libre, spécifique, éclairé, univoque**.

**Cookies** (P·34 à 36) : seuls les **strictement nécessaires** se passent de consentement. Préférences, statistiques et marketing l'exigent. « Tout refuser » doit être aussi visible que « Tout accepter ».

**Transferts hors UE** (P·37) : décision d'adéquation, clauses contractuelles types, BCR ou code de conduite. États-Unis : adéquation **partielle**, pour les seules entités certifiées **DPF**.

### CLOUD Act

Voir la section 7 bis (cours du 01/12/2026).

## 5. Privacy by Design ★★★

Protéger les données **dès la conception et pendant tout le cycle de vie** (P·39). Approche **proactive** : anticiper les risques avant de développer.

1. **Cadrer** : chef de projet + SSI + DPO. Une AIPD est-elle nécessaire ?
2. **Cartographier** : finalités, bases légales, nécessité, durées.
3. **Intégrer les mesures** : anonymisation, chiffrement, habilitations, traçabilité.

Les mots de la méthode (explications hors slides) :

- **SSI** : sécurité des systèmes d'information, l'équipe qui protège les outils et les données.
- **DPO** : délégué à la protection des données. Il informe, conseille, contrôle et parle avec la CNIL. Il n'est pas responsable de la conformité.
- **AIPD** : étude des risques pour les personnes, avant le traitement. Obligatoire si le risque est élevé (art. 35).
- **Habilitations** : qui peut voir ou modifier quoi. Chacun a seulement les accès utiles à son travail.

**Traitement** (P·48) ★★ : tout ce qu'on fait avec une donnée personnelle, automatisé ou non : collecter, enregistrer, organiser, conserver, consulter, utiliser, transmettre, effacer. Piège : consulter sans modifier, ou effacer, est déjà un traitement.

**Contrat avec le responsable du traitement** (P·50, art. 28) ★★ : il définit l'intervention du sous-traitant : quelles données, de quelle manière, combien de temps.

**Évaluation du sous-traitant** (P·53) : le client évalue Atos **avant et pendant** le contrat, par questionnaire (mesures de sécurité, conformité au RGPD, protection des données, sous-traitants d'Atos). Piège : le CADP-P, lui, est créé par Atos **avant** la signature.

**CADP**, la « carte d'identité » d'un traitement chez Atos (P·44 à 47) ★★ :

| Fiche | Rôle d'Atos | Moment |
|---|---|---|
| CADP-**C** (Controller) | Responsable de traitement | Avant le démarrage du traitement |
| CADP-**P** (Processor) | Sous-traitant d'un client | Avant la signature du contrat |
| CADP-**S** (Supplier) | Évalue ses fournisseurs : cloud, externalisation, sécurité (audit, pentest), sous-traitant ultérieur d'un projet client (P·47) | Avant la signature du contrat |

**Exemple du cours : application de fidélité** (P·40 à 43) ★★ : compte client = contrat, prospection = consentement, statistiques = intérêt légitime, géolocalisation = consentement, désactivée par défaut, jamais en continu.

- **Risques** : fuite de données, géolocalisation abusive, piratage de comptes, sous-traitant non sécurisé.
- **Mesures** : 2FA, chiffrement, journalisation, accès limités (moindre privilège, P·54), pseudonymisation (P·54), sous-traitants vérifiés, procédure en cas de violation, audit annuel.

**Sanctions de la CNIL** (P·59 à 64) ★★ :
- **Google, 325 M€** (sept. 2025) : publicités dans Gmail et cookies sans consentement valable.
- **Shein, 150 M€** (sept. 2025) : cookies publicitaires sans consentement valable.
- **Clearview, 20 M€** (2022) : reconnaissance faciale sans base légale.
- **Caloga, 80 000 €** (mai 2025) : consentement biaisé, retrait trop difficile.
- Bilan 2025 : environ 487 M€ et 83 sanctions.

**Autres textes** (P·66) ★★ : ePrivacy = cookies, traceurs et communications non sollicitées. DGA (Data Governance Act) = partage encadré et sécurisé des données dans l'UE. **Data Act = accès, portabilité et partage des données des produits connectés** (applicable depuis le 12/09/2025). NIS2 = cybersécurité des secteurs clés (énergie, transports, santé). AI Act = systèmes d'IA.

**Dans le monde** (P·66) : Royaume-Uni = UK-GDPR, version britannique du RGPD alignée sur l'UE. Japon = APPI, reconnaissance d'adéquation avec l'UE. Chine = PIPL, contrôle de l'État sur les transferts. Brésil = LGPD, très inspirée du RGPD. Californie = CCPA / CPRA, accès, suppression et opposition à la vente des données.

## 6. L'IA ★★★

- Algorithmes ⊃ IA ⊃ machine learning ⊃ deep learning (IA·11).
- Toutes les IA actuelles sont des IA **restreintes**. L'IA générale et la super-intelligence sont hypothétiques (IA·8).
- IA traditionnelle : elle **prédit**. IA générative : elle **crée** de nouveaux contenus : texte, images, musique, code (IA·10, IA·15).
- 3 avantages de l'IA : **automatiser** (gain de temps), **innover** (créativité augmentée), **personnaliser** (contenus adaptés, guidés par le prompt) (IA·18).
- Terme « intelligence artificielle » : proposition de 1955, atelier de **Dartmouth en 1956**, John McCarthy (IA·9) ★.

| Apprentissage | Principe | Exemple |
|---|---|---|
| Supervisé | Données étiquetées | Tumeurs sur radios annotées |
| Non supervisé | Trouver des groupes ou des anomalies | Netflix, fraude |
| Par renforcement | Essais, erreurs, récompenses | AlphaGo |
| Auto-supervisé | Le modèle crée ses étiquettes | GPT |

Midjourney utilise des **modèles de diffusion** (IA·15).

**Limites** (IA·22) : biais, hallucinations (faits inventés mais plausibles), dépendance, deepfakes, vie privée.

## 7. AI Act ★★★

- IA à haut risque + données personnelles = **AIPD et** évaluation de conformité AI Act, les deux textes se cumulent (IA·44). Réforme du RGPD COM(2025) 837 **pas adoptée** : 72 h, pas 96 h. L'Omnibus IA (2026/1744) est adopté, l'Omnibus RGPD non (IA·45).
- Exemple responsible by design : Produit → Design → Build → Intégration → RUN, security et responsibility by design en parallèle, exigences non remplies = consulter DPO, RSSI, Data manager (IA·62).

- Amendes (IA·42, art. 99) : pratique interdite 35 M€ ou 7 % (ex. notation sociale), autre manquement 15 M€ ou 3 %, **informations inexactes 7,5 M€ ou 1 % = l'entreprise trompe les autorités**, pas une IA qui se trompe [D, exemples hors slides].

- Textes européens autour de l'AI Act (IA·27) : DMA et DGA 2023, DSA et AI Act 2024 (en vigueur le 01/08/2024), Data Act 2025 (applicable le 12/09/2025), **AILD : retrait annoncé en février 2025**, CRA 2027.

**Quatre niveaux de risque** (IA·54 à 56) :

| Niveau | Règle | Exemple |
|---|---|---|
| Inacceptable | Interdit | Notation sociale, manipulation, biométrie à distance en temps réel |
| Élevé | Encadré : gestion des risques, données, traçabilité, humain, marquage CE | Recrutement (annexe III), dispositifs médicaux |
| Limité | Transparence | Chatbot |
| Minimal | Rien au-delà du RGPD | Domotique |

**Calendrier modifié par le règlement (UE) 2026/1744** (IA·39) :

| Date | Application |
|---|---|
| 01/08/2024 | Entrée en vigueur |
| **02/02/2025** | Pratiques interdites |
| 02/08/2025 | Modèles à usage général (GPAI) |
| **02/08/2026** | Transparence (art. 50) et sanctions |
| 02/12/2026 | Marquage des systèmes déjà sur le marché, nouvelles interdictions |
| 02/08/2027 | Bacs à sable réglementaires |
| **02/12/2027** | Haut risque, annexe III (reporté) |
| **02/08/2028** | Haut risque, annexe I (reporté) |

La page IA·36 montre l'**ancien** calendrier. Ne pas l'apprendre.

**Acteurs** (IA·63, 64) : le **fournisseur** développe, le **déployeur** utilise. Startup qui vend une IA = fournisseur. Hôpital qui l'achète = déployeur. Banque qui crée son scoring = **les deux**. Entreprise qui utilise ChatGPT par API = déployeur (déduit, réponse absente du support).

**Sept points de contrôle** (IA·58) : contrôle humain, robustesse et cybersécurité, vie privée, transparence, diversité et équité, bien-être sociétal, responsabilité.

**Méthode** (IA·53) : évaluer le risque → fixer les critères de conformité → itérer. Acteurs : data manager, DPO, usager, RSSI (IA·61).

**AI Act et RGPD se cumulent** (IA·44). L'AI Act porte sur la sécurité des produits. Le RGPD protège les personnes.

**RGPD et AI Act, deux textes complémentaires** (P·67) ★★ :

| | RGPD | AI Act |
|---|---|---|
| S'applique à | tout traitement de données personnelles, même par une IA | tout système d'IA, même sans donnée personnelle |
| Données | minimisation et exactitude (art. 5) | qualité et gouvernance (art. 10) |
| Documents | registre des traitements (art. 30) | documentation technique (art. 11) |
| Humain | accès, rectification, effacement (art. 15-17) | surveillance humaine, haut risque (art. 14) |
| Analyse | AIPD si le risque est élevé (art. 35) | classement par niveau de risque |

Points communs : approche par les risques, documentation, mesures techniques et organisationnelles, transparence. Piège : AIPD = RGPD, surveillance humaine = AI Act.

**Réforme du RGPD** (IA·45) : non adoptée. Le RGPD reste inchangé.

**Charte IA Atos Amplify** (IA·66) ★★ : outils autorisés, IA frugale, tout vérifier, confidentialité, transparence, droits d'auteur, signaler. ChatGPT public est interdit. Un outil non validé est interdit par défaut.

**À survoler** ★ : chiffres Gartner (IA·28 à 35), régulation dans le monde (IA·26), autorités françaises (IA·46), OpenAI en Italie : sanction de 15 M€ **annulée** en mars 2026 (IA·47).

## 7 bis. CLOUD Act et souveraineté (cours du 01/12/2026) ★★★

Support « CLOUD Act et souveraineté numérique ». `C·6` = page 6 de ce PDF.

- **CLOUD Act** = loi américaine du **23 mars 2018**. Les autorités US peuvent exiger d'un fournisseur soumis au droit américain les données qu'il « possède, détient ou contrôle », **où qu'elles soient**. Sans entraide judiciaire (MLAT), parfois sans prévenir le client (C·6).
- Critère = **contrôle**, pas lieu. Concernés : fournisseurs US (même datacenters en Europe), **filiales européennes** de groupes US, entreprises avec une activité suffisante aux USA. Pas concerné : fournisseur européen sans lien avec les USA (C·7).
- Frise : FISA 1978, PATRIOT Act 2001, **FISA 702** 2008 (vise les non-Américains hors des USA), CLOUD Act 2018, RISAA 2024, **702 expirée le 12/06/2026** mais collecte jusqu'à mars 2027 (C·8, C·14).
- Souveraineté numérique : 3 questions, **Où ? Qui ? Quelles lois ?** (C·9).
- **Art. 48 du RGPD** : une injonction étrangère n'est reconnue qu'avec un **accord international**. Obéir = jusqu'à **20 M€ ou 4 %** (art. 83). Refuser = sanctions US (C·12).
- Cas du cabinet d'avocats : **refuser hors entraide judiciaire, documenter, alerter la CNIL** [D] (C·15).
- 3 familles de risques : juridiques, techniques, éthiques et réputation (C·13).
- Au 01/12/2026 : **pas d'accord UE-USA** (seuls Royaume-Uni et Australie), DPF validé le 03/09/2025 mais **sous recours** (C·14).
- Réponses : **e-Evidence** applicable depuis le **18/08/2026**, **Data Act** fin des frais de changement de cloud le **12/01/2027**, DMA (7 gatekeepers, 10 % puis 20 %), **DORA** depuis le 17/01/2025, **NIS2** loi française **non promulguée**, EUCS bloqué, **SecNumCloud 3.2** par l'**arrêté du 12/08/2026**, S3NS (PREMI3NS) qualifiée (C·19-24).
- France : circulaire « cloud au centre » 2021, **loi SREN art. 31 (2024)** = cloud souverain obligatoire pour les données sensibles de l'État (C·25).
- Classer les données : générales = chiffrement par défaut, internes = CMK, sensibles = **BYOK** ou SecNumCloud, secrètes = **HYOK** (clés hors du cloud) (C·30).
- 4 leviers : fournisseur, clés, contrat, gouvernance (C·31).
- DPIA : dès **2 des 9 critères** du CEPD, **avant** le traitement (C·1).

**Pièges**
- Région UE d'un cloud américain = risque **réduit, pas supprimé** [S] (C·35).
- Le **Data Act ne protège pas** d'une injonction extraterritoriale [S] (C·35).
- Avec HYOK, le fournisseur ne remet que des données illisibles [S] (C·35).
- **CLOUD** Act (USA) ≠ **Data** Act (UE).

## 8. QCM du cours, avec réponses

**[S]** = réponse dans le support. **[D]** = réponse déduite du cours, car le support ne la donne pas.

### RGPD (P·73 à 85)

1. Principe de finalité ? → Pas d'objectif B avec des données collectées pour A. **[S]**
2. Pourquoi Excel n'est pas conforme pour les données des employés ? → Manque de sécurité. **[D]**
3. Reconnaissance faciale pour un parc à vélos ? → **Proportionnalité** non respectée. **[D]**
4. Transfert hors UE ? → **Les deux** cas : hébergement au Canada et partage avec une filiale indienne. Attention, plusieurs réponses possibles. **[D]**
5. Durée maximale de conservation ? → Le RGPD n'en prévoit pas. **[D]**
6. Données de citoyens indiens ? → Oui, la nationalité ne compte pas. **[D]**
7. « Dossiers papier, donc pas de RGPD » ? → **Faux**. **[D]**
8. Minimisation ? → Pas de données « au cas où ». Limiter les accès relève de la sécurité. **[D]**
9. L'anonymisation doit être ? → **Irréversible**. **[D]**
10. Qui prouve ? → **Moi** (accountability). **[D]**
11. Récupérer des données publiées sur les réseaux sociaux ? → Non. **[D]**
12. Transfert vers un prestataire américain sans garantie supplémentaire ? → S'il est **certifié DPF**. **[D]**
13. Données pseudonymisées (CJUE, C-413/23 P) ? → Pas toujours personnelles : cela dépend de la capacité du destinataire à réidentifier. **[D]**

Quiz de chapitre, tous **[D]** : 25 mai 2018 · cadre unifié dans l'UE · dès la conception · étape 2 = cartographier · 20 M€ ou 4 % · Shein = cookies · Data Act = produits connectés · AI Act = niveau de risque.

### IA : quiz de chapitre

- Tumeurs annotées = supervisé · Netflix = non supervisé · AlphaGo = renforcement · GPT-3 = auto-supervisé · fraude = non supervisé (IA·14). **[D]**
- IA générative : crée du nouveau · GPT : auto-supervisé · Midjourney : diffusion (IA·15). **[S]**
- Risque et impact (IA·23) : biais = candidat rejeté · hallucination = fausses statistiques · deepfake = chute de la bourse · dépendance = arrêt après une panne · vie privée = données médicales sans consentement · perte de compétences = difficulté à rédiger. **[D]**
- Avantage : productivité · hallucination : faits inventés plausibles · deepfakes : désinformation · concentration : effet réseau, barrières, géants (IA·24). **[D]**
- Interdictions : 2 février 2025 · annexe III : 2 décembre 2027 · amende : 35 M€ ou 7 % · réforme du RGPD : en négociation (IA·49). **[S]**
- Chatbot : risque limité · banque : fournisseur et déployeur · ChatGPT gratuit : non · livrable : note de transparence vérifiée (IA·69). **[S]**

### IA : QCM final (IA·71 à 77), tous [D]

1. Défi éthique → **A**, vie privée.
2. Transparence → **A**, publier les algorithmes.
3. Marché du travail → **A**, création de nouveaux emplois.
4. Éviter les biais → **B**, diversifier les données.
5. Risque de sécurité → **D**, deepfakes.
6. Stratégie → **C**, culture de l'IA responsable.
7. Régulations → **C**, cadre sûr et éthique.

## 9. Les pièges ★★★

- Pseudonymisé (réversible) ≠ anonymisé (irréversible).
- Amendes RGPD (2 % / 4 %) ≠ amendes AI Act (1 % / 3 % / 7 %).
- 72 h reste la règle. 96 h est une simple **proposition**.
- Haut risque : **2027 et 2028**, pas 2026.
- Les États-Unis ne sont pas « adéquats » en bloc.
- Incident de sécurité ≠ violation de données, si aucune donnée personnelle n'est touchée.
- Une IA de recrutement n'est **pas interdite**. Elle est à haut risque.
- Une donnée publique n'est pas une donnée libre.
- « Hébergé en France » ne protège pas du CLOUD Act, si le fournisseur est américain.
- **CLOUD** Act (États-Unis) ≠ **Data** Act (UE).

## 10. Points du support à corriger

- P·8 donne le même texte pour les avantages « économique » et « stratégique ». C'est probablement un copier-coller oublié.
- P·54 relie la protection dès la conception à l'article 28. C'est l'**article 25**. L'article 28 concerne les sous-traitants.
- P·58 parle de « PIA ». C'est le nom anglais de l'AIPD.
