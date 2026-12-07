# ScreenTimer ⏱️
 
Écran de minuteur à projeter pendant un **examen** ou une **pause** : temps restant, consignes et FAQ, avec le même affichage dans tous les locaux.
 
👉 **Ouvrir le ScreenTimer :** https://jdosec.github.io/5gesl1ri_2026-2027_e311_timeboardshare_breaktimer/
 
---
 
## Sommaire
 
1. [Utilisation rapide](#1-utilisation-rapide)
2. [Ce qu'affiche l'écran](#2-ce-quaffiche-lécran)
3. [Configurer l'écran](#3-configurer-lécran)
4. [Le fichier config.json (exemple)](#4-le-fichier-configjson-exemple)
5. [FAQ partagée avec Framapad](#5-faq-partagée-avec-framapad)
6. [Partager un écran avec un lien](#6-partager-un-écran-avec-un-lien)
7. [Pour les développeurs](#7-pour-les-développeurs)
 
---
 
## 1. Utilisation rapide
 
1. Ouvre le lien du ScreenTimer (ou double-clique sur `index.html` si tu as téléchargé le projet).
2. Clique sur **⚙** en haut à droite.
3. Remplis au minimum l'**heure de fin** (format `HH:MM`, par exemple `15:30`).
4. Clique sur **Appliquer**.
5. Mets le navigateur en plein écran avec **F11**.
 
C'est tout : le minuteur démarre tout seul.
 
---
 
## 2. Ce qu'affiche l'écran
 
### Le bandeau (en haut)
 
| Élément | Rôle |
|---|---|
| Mnémonique et titre | Le cours concerné, par exemple `INFOB318 — Examen de réseaux` |
| Minuteur (au centre) | Le temps restant |
| Heure / Début / Sortie / Fin | L'heure actuelle et les heures de l'épreuve |
| 🔄 | Change le mode d'affichage |
| ⚙ | Ouvre le panneau de configuration |
 
### La couleur du minuteur
 
| Couleur | Moment |
|---|---|
| Gris | Pas encore configuré (pas d'heure de fin) |
| Bleu | Avant le début : le minuteur compte jusqu'au début |
| Noir | Examen en cours |
| Vert | La sortie est autorisée |
| Orange | Moins de 10 minutes |
| Rouge | Moins de 3 minutes, ou terminé |
 
### Consignes et FAQ (en bas)
 
- **Consignes** : affichées sur 1 à 3 colonnes selon la place.
- **FAQ** : toutes les questions sont affichées ensemble. S'il y en a trop, elles passent sur plusieurs pages qui défilent toutes les 15 secondes (boutons ◀ ⏸ ▶).
- Tout ce qui est **ajouté** pendant l'examen est **surligné pendant 5 minutes** avec un badge « Nouveau ».
 
### Les 3 modes d'affichage (bouton 🔄)
 
| Mode | Affichage |
|---|---|
| Côte à côte | Consignes et FAQ en même temps |
| Alterné | Consignes, puis FAQ, en plein écran, toutes les 30 secondes |
| Dashboard | Deux cartes centrées |
 
---
 
## 3. Configurer l'écran
 
### Le panneau ⚙
 
| Champ | Exemple | Remarque |
|---|---|---|
| Fichier de config en ligne | `https://mensuel.framapad.org/p/mon-examen` | Optionnel, voir plus bas |
| Mnémonique | `INFOB318` | |
| Titre | `Examen — **Réseaux**` | Markdown accepté |
| Début | `13:00` | 🔓 / 🔒 pour verrouiller |
| Fin | `15:30` | 🔓 / 🔒 pour verrouiller |
| Sortie possible | `14:30` | Laisser vide si pas de sortie |
| Consignes | `- Calculatrice **interdite**` | Markdown, une consigne par ligne |
| FAQ | `Puis-je sortir ? = **Non**` | Une question par ligne : `Question = Réponse` |
 
**Les boutons :**
- **Appliquer** : applique les réglages sur cet écran.
- **Générer le lien** : crée un lien qui contient tous les réglages (voir partie 6).
- **Télécharger config.json** : crée le fichier de configuration à partir du formulaire (voir partie 4).
- **Réinitialiser** : revient à la configuration du dépôt.
 
> 🔒 **Cadenas** : verrouille l'heure de début ou de fin pour qu'on ne la change pas par erreur. Pour déverrouiller, il faut confirmer.
 
### Le Markdown accepté
 
| Écrire | Résultat |
|---|---|
| `## Titre` | Titre |
| `- élément` | Liste à puces |
| `1. élément` | Liste numérotée |
| `**gras**` | **gras** |
| `*italique*` | *italique* |
| `` `code` `` | `code` |
| `[texte](https://...)` | Lien |
| `> texte` | Citation |
| `---` | Ligne de séparation |
 
### Qui gagne si plusieurs réglages existent ?
 
Du moins prioritaire au plus prioritaire :
 
```
Valeurs de démo  <  config.json du dépôt  <  Fichier en ligne  <  Panneau ⚙  <  Paramètres dans le lien
```
 
Les réglages faits avec ⚙ ne valent **que pour cet écran** (et pour la session en cours du navigateur). « Appliquer » n'enregistre que les champs **réellement modifiés** : les autres continuent de suivre `config.json`, le fichier en ligne et le Framapad. Pour tout annuler : **Réinitialiser**.
 
---
 
## 4. Le fichier config.json (exemple)
 
Le fichier `config.json` contient la configuration **commune à tous les écrans**. On le place à côté de `index.html` dans le dépôt. Chaque écran le relit **toutes les 30 secondes** : il suffit de le modifier pour mettre tous les écrans à jour.
 
### Exemple à copier
 
```json
{
  "mnemo": "INFOB318",
  "title": "Examen de **réseaux** — Session de janvier",
  "start": "13:00",
  "end": "15:30",
  "leave": "14:30",
  "consignes": "## Matériel\n- Calculatrice **interdite**\n- GSM éteints et rangés dans le sac\n\n## Copie\n- Écrire son **nom** et son **matricule** sur chaque feuille\n- Répondre au stylo bleu ou noir",
  "faq": "Puis-je sortir avant l'heure ? = **Non**, sauf urgence\nPeut-on utiliser un dictionnaire ? = Oui, papier uniquement\nÀ qui poser une question ? = Levez la **main**"
}
```
 
### À quoi sert chaque ligne ?
 
| Clé | À mettre | Exemple |
|---|---|---|
| `mnemo` | Code du cours | `"INFOB318"` |
| `title` | Titre de l'épreuve (Markdown accepté) | `"Examen de **réseaux**"` |
| `start` | Heure de début (`HH:MM`) | `"13:00"` |
| `end` | Heure de fin (`HH:MM`) | `"15:30"` |
| `leave` | Heure à partir de laquelle on peut sortir, ou `""` | `"14:30"` |
| `consignes` | Les consignes, en Markdown | voir l'exemple |
| `faq` | Les questions, une par ligne : `Question = Réponse` | voir l'exemple |
| `pad` | *(optionnel)* Lien d'un Framapad pour la FAQ | `"https://mensuel.framapad.org/p/ma-faq"` |
| `source` | *(optionnel)* Lien d'un fichier de config en ligne | `"https://mensuel.framapad.org/p/mon-examen"` |
 
### ⚠️ Les pièges à éviter
 
- **Retour à la ligne** : dans le JSON, on ne peut pas aller à la ligne dans un texte. On écrit **`\n`** à la place.
  `"- GSM éteints\n- Calculatrice interdite"` → deux consignes sur deux lignes.
- **Guillemets** : chaque texte est entre `"guillemets droits"`. Pour mettre un guillemet *dans* un texte, écris `\"`.
- **Virgules** : une virgule à la fin de chaque ligne… **sauf la dernière**.
- **Heures** : toujours au format `HH:MM` (`09:00`, pas `9h`).
- **Vérifier** : en cas de doute, colle ton fichier sur https://jsonlint.com pour voir s'il est valide.
 
> 💡 **Le plus simple** : remplis le formulaire ⚙, clique sur **Télécharger config.json**, et mets le fichier obtenu dans le dépôt. Pas besoin d'écrire le JSON à la main.
 
### Format texte (pour un fichier en ligne)
 
Si tu utilises un **fichier en ligne** (Framapad, Google Drive, Dropbox), tu peux écrire en JSON comme ci-dessus, **ou** dans ce format plus simple :
 
```
mnemo: INFOB318
titre: Examen de réseaux
debut: 13:00
fin: 15:30
sortie: 14:30
 
[consignes]
## Matériel
- Calculatrice **interdite**
- GSM éteints
 
[faq]
Puis-je sortir avant l'heure ? = **Non**, sauf urgence
Peut-on utiliser un dictionnaire ? = Oui, papier uniquement
```
 
Le lien du fichier doit être **public** (lisible sans connexion). Deux façons de l'utiliser :
 
- **Dans l'adresse de la page** (conseillé, c'est aussi le lien à envoyer aux autres surveillants) :
```
https://jdosec.github.io/5gesl1ri_2026-2027_e311_timeboardshare_breaktimer/?config=https://mensuel.framapad.org/p/mon-examen
```
- **Dans ⚙ → Fichier de config en ligne**, puis **Appliquer** (valable seulement pour cet écran).
 
La page relit ce fichier **toutes les 30 secondes** : modifier le pad met à jour tous les écrans. Dans ⚙, le message **« ✔ Config chargée à … »** confirme que la lecture fonctionne.
 
> Si ce fichier contient une section `[faq]`, elle **remplace** la FAQ du Framapad de la partie 5.
 
---
 
## 5. FAQ partagée avec Framapad
 
[Framapad](https://framapad.org) est un document texte en ligne que plusieurs personnes peuvent modifier en même temps, sans compte.
 
1. Crée un pad sur https://framapad.org et copie son lien.
2. Mets ce lien dans `config.json` (clé `pad`) ou dans l'adresse de la page (`?pad=...`).
3. Pendant l'examen, écris les questions dans le pad, **une par ligne** :
```
Peut-on utiliser un dictionnaire ? = Oui, papier uniquement
```
4. Tous les écrans relisent le pad **toutes les 60 secondes** : la nouvelle question apparaît partout, surlignée « Nouveau ».
 
> La FAQ du Framapad **remplace** la FAQ du `config.json`.
 
---
 
## 6. Partager un écran avec un lien
 
1. Configure un écran avec ⚙.
2. Clique sur **Générer le lien** et copie le lien.
3. Envoie-le aux autres surveillants : en l'ouvrant, ils ont exactement le même écran.
 
On peut aussi écrire le lien à la main. Exemple :
 
```
https://jdosec.github.io/5gesl1ri_2026-2027_e311_timeboardshare_breaktimer/?mnemo=INFOB318&start=13:00&end=15:30&leave=14:30
```
 
| Paramètre | Rôle |
|---|---|
| `mnemo`, `title`, `start`, `end`, `leave` | Mêmes valeurs que dans `config.json` |
| `consignes`, `faq` | Texte, avec `\n` pour aller à la ligne |
| `config` | Lien d'un fichier de config en ligne |
| `pad` | Lien du Framapad pour la FAQ |
| `lock=start,end` | Verrouille les heures de début et de fin |
 
---