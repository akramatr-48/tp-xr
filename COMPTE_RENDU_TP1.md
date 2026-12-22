# TP1 - Découvrir la XR avec son smartphone

**Binôme :** JUST ME  
**Identifiant GitHub :** akramatr-48  
**Téléphone :** iPhone — modèle et version iOS à compléter après vérification dans Réglages

## Partie A - Capteurs

| Geste | Valeur qui change | Plage observée |
|---|---|---|
| Rotation à plat | **À mesurer : alpha/beta/gamma** | À compléter |
| Inclinaison avant/arrière | **À mesurer : beta** | À compléter |
| Inclinaison gauche/droite | **À mesurer : gamma** | À compléter |
| Déplacement de 50 cm sans rotation | Angles : normalement peu ou pas de changement; accélérations pendant le mouvement | À compléter |

| Mesure | Distance imaginée (cm) |
|---|---:|
| 1 | À compléter |
| 2 | À compléter |
| 3 | À compléter |

**Norme au repos :** proche de 9,8 m/s², à relever sur le téléphone.

**Analyse**

1. Le test mesure principalement l'orientation 3DoF; il mesure aussi des accélérations, mais ne fournit pas directement une mesure fiable de la position 6DoF. Il manque la compensation de la dérive par une caméra ou un autre suivi spatial.
2. Une petite erreur ou un bruit dans l'accélération linéaire est intégré pour obtenir la vitesse, puis intégré une nouvelle fois pour obtenir la position. L'erreur grandit donc avec le temps.
3. Le téléphone ou le casque peut corriger la dérive avec ses caméras grâce au SLAM, qui estime la pose à partir de points visuels observés dans la scène.

## Partie B - Réalité augmentée

| Condition | Stabilité (0-3) | Observation |
|---|---:|---|
| Sol texturé, lumière normale | À compléter | À compléter |
| Mouvement rapide | À compléter | À compléter |
| Lumière faible | À compléter | À compléter |
| Surface blanche unie | À compléter | À compléter |
| Main devant l'objet | À compléter | À compléter |

Cette expérience est de l'AR avec une compréhension partielle de l'espace. Le réel reste visible,
le système estime le sol et peut conserver l'objet par rapport à la pièce, donc le suivi est 6DoF.
On parle plutôt d'AR avancée que de MR complète si l'objet n'est pas réellement masqué par
les objets réels.

## Partie C - Panorama 360°

| Critère | AR | Panorama |
|---|---:|---:|
| Champ de vision perçu | À noter /5 | À noter /5 |
| Qualité et stabilité de l'image | À noter /5 | À noter /5 |
| Suivi des mouvements | À noter /5 | À noter /5 |
| Présence ressentie | À noter /5 | À noter /5 |

**À noter :** une forte immersion technique ne garantit pas une forte présence. Deux canaux
sensoriels absents sont le son spatial et le toucher/haptique. Ils renforcent probablement
l'ancrage du corps dans la scène.

## Partie D - Budget de temps par image

Calculs fixes :

| Cadence | Budget |
|---:|---:|
| 72 Hz | 13,9 ms |
| 90 Hz | 11,1 ms |
| 120 Hz | 8,3 ms |

À 90 Hz avec 7 ms de rendu GPU, il reste environ **4,1 ms** pour la logique et la physique.

Une logique prenant 20 ms donne au maximum **50 images/s** (`1000 / 20`). Au-delà d'environ
20 ms de latence, le décalage peut devenir perceptible dans un casque, ce qui réduit le confort.

| Cadence nominale mesurée | Budget affiché | Budget calculé |
|---:|---:|---:|
| À compléter | À compléter | `1000 / cadence` |

| Charge | IPS mesurées | Verdict |
|---:|---:|---|
| 0 ms | À compléter | À compléter |
| 5 ms | À compléter | À compléter |
| 10 ms | À compléter | À compléter |
| 15 ms | À compléter | À compléter |
| 20 ms | À compléter | À compléter |
| 30 ms | À compléter | À compléter |

## Partie E - Études de cas

| Besoin | Contexte | Technologie | Dispositif / logiciel | Indicateur |
|---|---|---|---|---|
| A - Formation dangereuse | Virtuel | VR | Casque VR + moteur 3D / Unity | Erreurs commises, temps de réussite |
| B - Instructions atelier | Réel | AR | Lunettes ou tablette AR + model-viewer / Unity | Nombre d'erreurs de maintenance |
| C - Meuble chez un client | Hybride | AR/MR | Smartphone ou tablette AR + modèle à l'échelle réelle | Conformité de l'échelle, temps de validation |
| D - Site inaccessible | Virtuel | VR | Casque ou application 360° | Temps de visite, taux de réponse aux questions |

**Filtre Besoin C**

- Représentation/manipulation 3D : oui.
- Avantage sur vidéo/2D : oui, l'échelle et le placement dans la pièce réelle sont utiles.
- Dispositif portable et utilisable : oui pour une tablette ou un smartphone.
- Coût acceptable : oui si la visite est limitée à une tablette.

**Filtre Besoin D**

- Représentation 3D : oui si la visite doit donner une impression spatiale.
- Avantage sur vidéo/2D : oui pour explorer librement.
- Dispositif utilisable : casquette de visite ou casque peut être acceptable.
- Coût : un casque peut être trop cher. Une visite 360° sur téléphone ou ordinateur
  constitue alors une solution plus simple.

**Concept XR proposé**

- Domaine : éducation
- Utilisateur/contexte : étudiant en sciences réalisant une expérience en laboratoire
- Problème : éviter les erreurs avant la manipulation d'un équipement réel
- Technologie : VR pour la répétition sûre et AR pour l'aide contextualisée lors du TP réel
- Indicateur 1 : taux d'erreurs en laboratoire
- Indicateur 2 : temps nécessaire pour réussir la procédure
