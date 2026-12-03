# Cordée

Jeu de dés multijoueur en ligne, gratuit, sans compte. Grimpe sur 11 voies (2 à 12), prends des risques, et plante trois drapeaux avant les autres.

## Jouer

1. Ouvre le jeu, entre ton nom et clique sur **Créer une partie en ligne**.
2. Envoie le **lien d'invitation** (ou le code de 4 caractères) à tes amis. Jusqu'à 6 joueurs.
3. Lance la partie. Chacun joue sur son téléphone ou son ordinateur.

Le jeu s'installe comme une application (bouton « Installer » du navigateur, ou « Sur l'écran d'accueil » sur iPhone) et s'ouvre même sans réseau, en mode « Jouer à plusieurs sur cet appareil ».

## Règles

- À ton tour, lance 4 dés et forme deux paires. Chaque somme fait monter un grimpeur sur la voie du même numéro.
- Tu as 3 grimpeurs par tour. Une fois posés, seules leurs voies peuvent avancer.
- Relance autant que tu veux. Si aucune paire ne peut avancer, tu dévisses et perds le gain du tour.
- Installe ton camp pour garder ta progression. Au sommet d'une voie, tu plantes ton drapeau et elle se ferme aux autres.
- Le premier à 3 drapeaux gagne.

## Comment marche le multijoueur

Pas de serveur à maintenir : les navigateurs se parlent directement (WebRTC) grâce à [PeerJS](https://peerjs.com/), dont le service gratuit de mise en relation sert uniquement à ce que les joueurs se trouvent. Le créateur de la partie est l'hôte : il garde l'état du jeu et le transmet aux autres. Si l'hôte quitte, un autre joueur peut reprendre la partie en un clic. Après un rechargement, on retrouve sa place en gardant le même nom.

## Fichiers

- `index.html` : le jeu complet (règles, affichage, réseau)
- `peerjs.min.js` : PeerJS 1.5.4 (licence MIT, voir `peerjs.LICENSE`)
- `sw.js`, `manifest.webmanifest`, icônes : l'installation en application et le mode hors ligne

Hébergé gratuitement avec GitHub Pages, sans étape de build.
