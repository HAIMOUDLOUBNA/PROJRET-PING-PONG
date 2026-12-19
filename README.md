# Projet 8 : Ping-pong (Unity 6)

## Lancer le projet
1. Unity Hub > Add > Add project from disk > dossier `PingPong` (Unity 6 ; accepter la version proposée si différente).
2. Si Unity demande d'activer le nouvel Input System : **Yes** (l'éditeur redémarre).
   Sinon vérifier : Project Settings > Player > Active Input Handling = Input System Package.
3. La scène se construit automatiquement. Sinon : menu **PingPong > Construire la scène**.
4. Ouvrir `Assets/Scenes/PingPong.unity`, puis **Play** (cliquer dans la fenêtre Game).

## Commandes
| Action | Joueur 1 | Joueur 2 |
|---|---|---|
| Déplacer | WASD (ZQSD sur AZERTY) | Flèches |
| Servir | Espace | Entrée ou Ctrl droit |

F1 : joueur 2 contrôlé par l'ordinateur. R : recommencer.

## Comment jouer
11 points avec 2 d'écart. Placez la raquette sur la trajectoire. Le point d'impact et le
mouvement de la raquette dirigent la balle et donnent l'effet.

## Scripts
- `Core/` (C# simple, testable) : MatchScore, RallyJudge, Ballistics.
- `Game/` : Ball (collisions), Referee, MatchController, ServeController, PaddleStriker,
  SpinForce, Paddle, KeyboardController, AIController, Hud, HitSound.
- Réglage de l'effet : `k` dans le composant SpinForce de la balle.

## Bogues connus et limites
- Une balle avec beaucoup d'effet latéral visée près du bord peut sortir.
- La hauteur de la raquette suit la balle automatiquement.
- La direction des coups est calculée (trajectoire balistique) ; les rebonds sur la table sont physiques.
- Le second tronçon du service est assisté.
- Gravité réduite à 5 m/s² pour la jouabilité.
- Une volée est toujours comptée comme faute.

## Tests
Window > General > Test Runner > EditMode > Run All (11 tests).
