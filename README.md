# 📊 Calculateur de Moyenne LMD

Calculateur de moyenne universitaire pour le système **LMD algérien**. Aucune dépendance, un seul fichier HTML.

## ✨ Fonctionnalités

- **3 modes de calcul** : TD (40%) + Examen (60%), Examen uniquement, Pourcentages libres
- **Coefficients et crédits** configurables par module
- **Calcul automatique** de la moyenne du module en temps réel
- **Résultats détaillés** : mention, crédits obtenus, modules validés
- **Tableau récapitulatif** par module avec code couleur (validé / non validé)
- **Responsive** : fonctionne sur mobile, tablette et desktop
- **Zéro dépendance** : un seul fichier `index.html`

## 🚀 Déploiement sur GitHub Pages

1. **Forker** ou créer un nouveau dépôt
2. Mettre `index.html` à la racine
3. Aller dans **Settings → Pages**
4. Source : `Deploy from a branch` → branche `main` → dossier `/root`
5. Cliquer **Save**

Votre site sera disponible à :  
`https://<votre-username>.github.io/<nom-du-repo>/`

## 📁 Structure

```
/
└── index.html    ← tout le code (HTML + CSS + JS)
└── README.md
```

## 🛠️ Personnalisation

### Changer les modules par défaut

Dans le fichier `index.html`, chercher la variable `defaults` :

```js
const defaults = [
  { name: "Analyse mathématique", coef: 3, credit: 6 },
  { name: "Algèbre",              coef: 3, credit: 6 },
  { name: "Physique générale",    coef: 2, credit: 4 },
  { name: "Algorithmique",        coef: 3, credit: 6 },
  { name: "Électronique",         coef: 2, credit: 4 },
];
```

Modifier les noms, coefficients et crédits selon votre filière.

### Changer les couleurs

Les couleurs sont définies dans les variables CSS au début du `<style>` :

```css
:root {
  --accent: #2d5be3;   /* couleur principale (boutons, liens) */
  --bg:     #f7f6f3;   /* fond de page */
  --surface: #ffffff;  /* fond des cartes */
}
```

## 📋 Conditions officielles (ENS Kouba / Mulhaqqa Medea)

D'après la circulaire officielle de la المدرسة العليا للأساتذة بالقبة :

L'étudiant est **admis sans rattrapage** si **toutes** ces conditions sont réunies :

1. **Moyenne annuelle ≥ 10/20** — calculée comme (Moy. S1 + Moy. S2) / 2
2. **Aucune note éliminatoire** — aucun module avec moyenne < 5/20
3. **Moyenne annuelle par matière ≥ 8/20**
4. **Non exclu(e)** pour absences ou conseil disciplinaire
5. **Règle de séparation des semestres** — S1 et S2 d'un même module ne se compensent pas

**Droit au rattrapage :** tout module dont la moyenne semestrielle est < 10/20.

**Admis avec dettes (Arrsada) :** l'étudiant est admis mais doit passer les rattrapages des modules < 10/20.

## 📐 Formule de calcul

```
Moyenne module = TD × 0.40 + Examen × 0.60

Moyenne générale = Σ (Moyenne_module × Coefficient) / Σ Coefficients
```

| Moyenne | Mention       |
|---------|---------------|
| ≥ 16    | Très bien     |
| ≥ 14    | Bien          |
| ≥ 12    | Assez bien    |
| ≥ 10    | Passable      |
| < 10    | Insuffisant   |

## 📄 Licence

MIT — libre d'utilisation et de modification.
