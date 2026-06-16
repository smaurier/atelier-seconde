# Présentation métier développeur — Guide minute par minute

**Public :** élèves de seconde en stage  
**Durée :** 10h30 → 12h00 (90 min)  
**Fichier atelier :** `atelier.html` — ouvrir dans Chrome avant de commencer

---

## Checklist avant de commencer

- [ ] `atelier.html` ouvert dans Chrome
- [ ] YouTube ouvert dans un autre onglet
- [ ] Claude.ai ou ChatGPT ouvert dans un autre onglet
- [ ] Éditeur de code ouvert avec `atelier.html` visible (VS Code, Notepad++, peu importe)
- [ ] Écran dupliqué ou projeté

---

## 10h30 – 10h35 | Accueil + brise-glace

**Tu dis :**
> "Salut, je m'appelle Sylvain, je suis développeur web. Aujourd'hui c'est pas un cours, c'est une conversation. Vous avez le droit de répondre n'importe quoi, même faux — surtout faux en fait."

**Tu demandes :**
> "Vous utilisez quoi le plus sur votre téléphone ?"

Laisser répondre. Retenir mentalement 2-3 applis citées — les réutiliser tout au long.

**Tu conclus :**
> "Derrière chacune de ces applis, il y a des développeurs. On va voir aujourd'hui ce que ça veut dire concrètement."

---

## 10h35 – 10h50 | Le "faux hack" + front/back-end

**Sans prévenir, ouvrir YouTube dans le navigateur.**

1. Appuyer sur `F12`
2. Cliquer sur l'icône de sélection d'élément (coin haut-gauche des DevTools)
3. Cliquer sur le titre de la page ou un gros texte visible
4. Modifier le texte en direct

**Tu demandes :**
> "À votre avis, j'ai hacké YouTube ?"

Laisser la tension 5 secondes.

**Tu révèles :**
> "Non. J'ai juste modifié ce que MON navigateur affiche. Les vraies données sont toujours sur les serveurs de YouTube. Si j'actualise, tout revient."

Actualiser. Tout revient.

**Tu expliques :**
> "Ce que je viens de modifier, c'est le front-end. Ce que je n'ai pas touché — les vraies vidéos, les vrais comptes, les vrais likes — c'est le back-end."

**Analogie restaurant (rapide) :**
- Front-end = la salle, le menu, ce que tu vois
- Back-end = la cuisine, ce qui produit vraiment

**Tu demandes :**
> "Quand vous likez une vidéo sur YouTube, ça se passe où — en cuisine ou en salle ?"

Réponse attendue : les deux. Le bouton cliqué = la salle. Le like enregistré en base de données = la cuisine.

**Montrer l'URL :**
```
https://youtube.com/watch?v=xyz
```
> "C'est exactement comme une adresse postale."
- `youtube.com` = le bâtiment
- `/watch` = l'étage
- `?v=xyz` = la pièce précise

> "Quand vous tapez ça, votre téléphone demande à un serveur quelque part dans le monde de vous envoyer cette ressource."

---

## 10h50 – 11h05 | Démonter une appli qu'ils connaissent

Prendre l'appli la plus citée au départ (TikTok, Insta, peu importe).

**Tu demandes :**
> "À votre avis, quand vous ouvrez TikTok, il se passe combien d'étapes ?"

Laisser deviner. Puis dérouler :

| # | Couche | Ce qu'elle fait |
|---|--------|-----------------|
| 1 | **Front-end** | L'interface, les boutons, les animations |
| 2 | **Back-end** | Récupère ton compte, tes abonnements, tes préférences |
| 3 | **Base de données** | Stocke vidéos, likes, commentaires, comptes |
| 4 | **Algorithme** | Choisit quelles vidéos te montrer |
| 5 | **IA** | Affine les recommandations en continu |
| 6 | **CDN / Cloud** | Envoie la vidéo depuis un serveur proche géographiquement |

> "Une seule appli = des dizaines de métiers différents."

**Les métiers de l'ESN (rapide) :**
- Développeur front-end
- Développeur back-end
- Designer UI/UX
- Chef de projet
- QA / testeur
- DevOps
- Data / IA

> "Une ESN met toutes ces compétences au service d'autres entreprises — des banques, des hôpitaux, du e-commerce, des industriels."

**Tu demandes :**
> "À votre avis, dans ces métiers, lequel a besoin d'être le plus fort en maths ?"

Casser l'idée reçue : la plupart des métiers du web demandent surtout de la logique, de la curiosité et de la méthode. Les maths pures, c'est surtout la data et l'IA.

---

## 11h05 – 11h10 | Toi — très court

Montrer TribuZen ou la page de l'atelier.

> "Moi j'ai commencé par le front-end, l'interface, le design. Depuis quelques années j'élargis vers le back-end. Je construis en ce moment une appli pour organiser des tâches en famille — les enfants gagnent des points quand ils font leurs corvées."

> "Ce que je veux vous dire c'est : on ne maîtrise jamais tout. On apprend en permanence. Le métier c'est ça."

**Phrase clé à placer :**
> "On ne devient pas développeur en six mois sur TikTok."

*(Salaire → garder pour les questions libres si ça vient)*

---

## 11h10 – 11h50 | Atelier pratique

Ouvrir `atelier.html` dans l'éditeur et dans Chrome côte à côte.

### Étape 1 — Observer (3 min)

> "HTML = la structure. CSS = le style. JavaScript = le comportement."

Montrer : un paragraphe, une couleur, un bouton qui compte. Rien de plus.

---

### Étape 2 — Modifier (10 min)

Leur dire de changer :

| Quoi | Où dans le code |
|------|-----------------|
| Le titre | `<h1>Mon super compteur</h1>` |
| La couleur de fond | `--couleur-fond: #4A90D9;` |
| Le texte du bouton | `>Cliquer !<` |
| Le chiffre de départ | `let nombre = 0;` |

Circuler, regarder, commenter.

**Si quelqu'un casse sa page :**
> "C'est exactement ce qui arrive tous les jours. On appelle ça un bug. Le métier c'est 50% écrire du code, 50% comprendre pourquoi ça marche pas."

Montrer comment retrouver l'erreur : une virgule manquante, une guillemet oubliée.

---

### Étape 3 — Mini défi (10 min)

Proposer au choix :

**Option A — Bouton reset**
> "Essayez d'ajouter un deuxième bouton qui remet le compteur à zéro."

Solution (ne pas donner immédiatement) :
```html
<button onclick="reinitialiser()">Remettre à zéro</button>
```
```javascript
function reinitialiser() {
  nombre = 0;
  document.getElementById("compteur").innerText = nombre;
}
```

**Option B — Couleur aléatoire**
> "Changez la couleur du fond quand on clique."

Solution :
```javascript
function changerCouleur() {
  const couleurs = ["#E74C3C", "#2ECC71", "#F39C12", "#9B59B6", "#1ABC9C"];
  const aleatoire = couleurs[Math.floor(Math.random() * couleurs.length)];
  document.body.style.backgroundColor = aleatoire;
}
```

Ne pas donner la réponse immédiatement. Poser des questions :
> "Où est-ce que vous pensez qu'il faut modifier ?"

---

### Étape 4 — Demander à l'IA (10 min)

Taper devant eux dans Claude ou ChatGPT :

**Prompt précis :**
> *"Génère un bouton HTML qui change la couleur de fond aléatoirement au clic."*

Prendre le code. Le coller. Ça marche.

**Puis faire exprès de taper un prompt ambigu :**
> *"Améliore ce code."*

Le résultat sera trop complexe, à côté, ou incompréhensible sans contexte.

**Tu dis :**
> "L'IA est très forte pour générer. Elle est nulle pour décider ce que vous voulez vraiment. Ça, c'est votre boulot."

> "Et si vous ne comprenez pas le code qu'elle génère, vous ne pouvez pas l'intégrer, le corriger, ni l'expliquer à votre équipe."

---

## 11h50 – 11h58 | Questions libres

> "Là vous pouvez me demander n'importe quoi."

### Réponses prêtes

**Salaire ?**
> "C'est un métier où les opportunités sont encore réelles. Un junior à Lyon tourne autour de 28-35k. Confirmé 40-50k. Senior et au-delà, ça dépend des responsabilités et des spécialisations. Freelance, c'est plus, mais c'est une autre vie."

**L'IA va pas tout remplacer ?**
> "Elle remplace déjà certaines tâches répétitives. Elle ne remplace pas quelqu'un qui comprend un problème, qui parle à un client, qui fait des choix d'architecture, qui prend des décisions. Pour l'instant."

**Études ?**
> "Il y a mille chemins. BTS, BUT, licence, école, autodidacte. Ce qui compte c'est ce que vous savez faire et ce que vous avez construit."

**C'est pour les geeks ?**
> "Le stéréotype est complètement faux. Les meilleurs développeurs que je connais sont souvent ceux qui savent communiquer, qui comprennent les utilisateurs, qui ont des intérêts larges."

---

## 11h58 – 12h00 | Conclusion

> "Ce que j'espère que vous retenez aujourd'hui, c'est pas une définition. C'est que les applis que vous utilisez tous les jours sont construites par des humains normaux qui ont appris progressivement."

> "Le numérique c'est pas réservé aux génies. C'est réservé aux curieux."

**Dernière question :**
> "Qu'est-ce qui vous a le plus surpris ?"

Écouter deux-trois réponses. Remercier.

---

## Structure du dossier

```
atelier-dev/
├── README.md       ← ce fichier
└── atelier.html    ← fichier atelier élèves
```
