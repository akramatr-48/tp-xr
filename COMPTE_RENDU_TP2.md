# TP2 - Construire une scène XR interactive

**Binôme :** JUST ME
**Identifiant GitHub :** akramatr-48
**Téléphone :** iPhone - modèle et version iOS à compléter
**Navigateur :** à compléter
**A-Frame :** 1.7.1

## Adresse

https://akramatr-48.github.io/tp-xr/tp2_salle.html

## Cas d'usage

| Question | Réponse |
|---|---|
| Qui utilise l'application, dans quel contexte ? | Un étudiant en santé ou en formation, debout dans une salle |
| Quel résultat doit-il obtenir ? | Identifier trois instruments et les déposer dans leurs zones |
| Quelle interaction est essentielle ? | Viser, saisir, déposer, annuler |
| Sur quel matériel tester ? | iPhone avec gyroscope et toucher, sans casque |
| Quelles contraintes ? | Prototype pédagogique, courte session, aucune manette |

Indicateurs proposés : temps pour terminer la mission et nombre d'erreurs de dépôt.

## Test de fumée

| Vérification | Résultat |
|---|---|
| Ciel bleu et cube rouge | À compléter |
| Tête suivie par gyroscope | À compléter |
| Échelle plausible | À compléter |

## Tableau 2.1 - Expériences sur l'environnement

| Expérience | Effet observé | Conclusion |
|---|---|---|
| Table_A déplacée | À compléter | Un enfant suit son parent |
| Table_A à l'échelle 3 | À compléter | Une mauvaise échelle nuit à la perception |
| Roughness Table_B à 0.05 | À compléter | Matériau PBR plus brillant |
| Lumière directionnelle supprimée | À compléter | La lumière donne les indices de profondeur |
| Lumière ambiante supprimée | À compléter | L'éclairage ambiante complète la profondeur |

## Tableau 2.2 - Hauteur des yeux

| Hauteur | Impression |
|---|---|
| 1,0 m | À compléter |
| 1,6 m | À compléter |
| 2,5 m | À compléter |

**Angle du curseur :** `2 × arctan(0,02 / 1) ≈ 2,29°` de diamètre.

**Objectif visé à 1,8 m :** `2 × arctan(0,04 / 1,8) ≈ 2,55°`.

## Hiérarchie de la scène

```text
scene
├── Environnement
│   ├── Sol
│   ├── Murs
│   ├── Table_A
│   ├── Table_B
│   └── Panneau
├── Zones
├── Instruments
└── rig
    └── tete
        └── curseur
```

## Tableau 2.3 - Six tests

| Test | Résultat |
|---|---|
| 1 Survol | À compléter |
| 2 Saisie | À compléter |
| 3 Annulation | À compléter |
| 4 Dépôt correct | À compléter |
| 5 Dépôt incorrect | À compléter |
| 6 Téléportation | À compléter |

Temps terminé : À compléter
Nombre d'erreurs : À compléter

## Tableau 2.4 - Couches d'interaction

| Couche | Élément dans le code |
|---|---|
| Action abstraite | Événement `click` du curseur et entrée utilisateur sur l'écran |
| Composant d'interaction | Composant `instrument` et raycaster `objects: .interactif` |
| Règle métier | Composant `zone-depot` comparant `inst.data.zone` à `this.el.id` |
| Système de scénario | `jeu.score`, `jeu.erreurs`, `jeu.t0`, panneau et `TERMINÉ` |

## Machine à états

```text
libre --mouseenter--> survole
survole --mouseleave--> libre
survole --click--> saisi
saisi --retoucher--> libre
saisi --zone correcte--> depose
saisi --zone incorrecte--> libre
```

## Tableau 2.5 - Test de charge

| Sphères | Triangles | Appels | FPS | Budget tenu ? |
|---:|---:|---:|---:|---|
| 0 | À compléter | À compléter | À compléter | À compléter |
| 50 | À compléter | À compléter | À compléter | À compléter |
| 100 | À compléter | À compléter | À compléter | À compléter |
| 200 | À compléter | À compléter | À compléter | À compléter |
| 400 | À compléter | À compléter | À compléter | À compléter |

## Tableau 2.6 - Optimisation

| Version | Segments | Triangles | FPS |
|---|---:|---:|---:|
| Avant | 32 × 32 | À compléter | À compléter |
| Après | 8 × 8 | À compléter | À compléter |

## Tableau 2.7 - Plan de test

| Test | Procédure | Résultat | Remarques |
|---|---|---|---|
| Démarrage | Ouvrir la bonne scène sans erreur | À compléter | À compléter |
| Suivi | Tourner le téléphone | À compléter | À compléter |
| Interaction | Sélectionner, saisir, déposer, annuler | À compléter | À compléter |
| Locomotion | Toucher le sol pour atteindre toutes les zones | À compléter | À compléter |
| Récupération | Reprendre après une mauvaise zone | À compléter | À compléter |
| Confort | Trois minutes d'utilisation | À compléter | Gêne de 0 à 3 |

## Mini-projet

Choisir au moins un bonus : bouton d'aide, quatrième instrument, vibration différenciée,
mode difficile ou panneau plus lisible. Ajouter ici le besoin utilisateur répondant à la
modification choisie, puis le test utilisateur effectué avec un camarade.

## Questions de révision

1. OpenXR joue le rôle d'interface standard entre l'application et le runtime XR.
2. XR Origin conserve le lien entre l'origine utilisateur, la tête et les périphériques; on déplace le rig pour déplacer l'utilisateur sans désynchroniser la caméra.
3. Un Collider détecte les contacts. Un Rigidbody fait participer un objet à la simulation physique.
4. Cibler, donner un retour, recevoir l'action, appliquer une règle métier et confirmer.
5. À 90 Hz, une image dure `1000 / 90 ≈ 11,1 ms`.
6. Le profilage sur l'appareil cible évite les illusions du bureau et révèle les vraies limites de calcul, mémoire et chaleur.
