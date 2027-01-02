# BINARY

Deux logiciels pour les visuels de tes sons. Sans connexion, rien à installer.

| | Windows 10 ou 11 | Mac |
|---|---|---|
| **Binary FX, le plugin** pour Premiere Pro, After Effects, DaVinci… | [Télécharger](https://github.com/LeBoonDuBoon/binary-logiciels/raw/main/BinaryFX_Plugin.zip) (28 Mo) | [Télécharger](https://github.com/LeBoonDuBoon/binary-logiciels/raw/main/BinaryFX_Plugin_Mac.zip) (32 Mo) |
| **Binary FX, le logiciel**, sans rien d'autre à avoir | [Télécharger](https://github.com/LeBoonDuBoon/binary-logiciels/raw/main/BinaryFX.exe) (27 Mo) | |
| **Binary Text**, tes paroles en rythme | [Télécharger](https://github.com/LeBoonDuBoon/binary-logiciels/raw/main/BinaryText.exe) (75 Mo) | |

Au premier lancement, Windows peut afficher « Windows a protégé votre ordinateur », parce que les logiciels ne sont pas signés. Clique sur « Informations complémentaires », puis « Exécuter quand même ».

## Binary FX

57 effets pour tes clips. Tu mets ta vidéo, tu choisis un effet, tu exportes en MP4.

- **Tracker** : 19 styles de cadres, de liens et de textes qui suivent l'image, tous réglables
- **Profondeur** : texte derrière toi, scanner 3D, brume, rayon de lumière, hologramme en lignes
- **Points** : ta vidéo en points et en lignes, en relief, dans le noir
- **Personne** : paperboard (toi en figurine de carton, sur le fond que tu veux), heat map, silhouette, clones, négatif
- **Image et temps** : vision nocturne, datamosh, ASCII, échos, pose longue

## Le plugin Binary FX

Prévu pour Premiere Pro, After Effects, DaVinci Resolve, Vegas (Windows), FL Studio et Ableton.

Dans Premiere Pro : pose Binary FX sur ton clip, puis choisis l'effet dans ses options. L'image change tout de suite, et seuls les réglages de cet effet s'affichent. « Réglages affichés » sur « Tout » montre les autres. Paperboard ne garde que la personne : pose-le sur ton clip, et mets le fond que tu veux sur la piste du dessous. Si la lecture saccade avec un effet de personne, mets « Détection » sur « Rapide », puis reviens sur « Précise » pour le rendu. « Choisir l'effet… » ouvre une fenêtre avec tous les effets joués sur ton plan.

**Windows** : dézippe, ferme tes logiciels, puis lance `Installer.cmd`. Pour enlever le plugin : `Désinstaller.cmd`.

**Mac** (macOS 11 ou plus récent, Apple ou Intel) : dézippe, ferme tes logiciels, puis lance `Installer.command`. Le Mac refuse la première fois, parce que le plugin n'a pas de signature payante d'Apple. Clique sur « Terminé », ouvre Réglages Système > Confidentialité et sécurité, descends en bas et clique sur « Ouvrir quand même ». Si ça bloque encore : ouvre le Terminal, tape `bash` puis un espace, glisse `Installer.command` dedans et appuie sur Entrée.

Le plugin est tout neuf et n'a pas encore été essayé dans les vrais logiciels, surtout sur Mac : si ça bloque quelque part, dis-le. La version Mac a une mise à jour de retard : ses contours de personnes sont un peu moins fins.

## Binary Text

Tu mets ton son, tu colles tes paroles, elles s'écrivent en rythme. Tu exportes en MP4 pour TikTok, Instagram ou YouTube.

- **Calage tout seul** : le logiciel écoute le morceau et place chaque mot, en quelques secondes. Les lignes dont il doute sont en orange, à vérifier.
- **Calage à la main** : « Cale sur le son », puis la barre d'espace au début de chaque ligne ou de chaque mot. Les blocs se déplacent ensuite à la souris.
- **14 styles** : 4 façon Brat (Page, Mot, Ligne, Mur) et 10 matières, dont chrome, 3D, verre, gonflé, thermique et encre
- Il lit aussi les paroles en .txt, .lrc et .srt

Binary FX se sert de Depth Anything V2 Small et de MediaPipe (Google), sous licence Apache 2.0. Le suivi des personnes a été réglé avec les annotations de COCO 2017 (cocodataset.org, CC BY 4.0).

Binary Text se sert de Whisper (OpenAI), sous licence MIT : voir `Licences_BinaryText.txt`.
