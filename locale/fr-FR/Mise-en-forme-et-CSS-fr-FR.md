**Résumé** : Ce guide explique la stratégie CSS en 3 niveaux de StartER, du style sémantique avec Pico CSS via CDN jusqu'au CSS par composant et à la configuration de frameworks personnalisés.

**Ce que vous apprendrez :**
- Comprendre la philosophie CSS agnostique et "classless" de StartER
- Personnaliser le thème global via les variables CSS de Pico dans `src/react/index.css`
- Ajouter des fichiers CSS par composant avec Vite
- Configurer Tailwind CSS ou un autre framework CSS si désiré

## Présentation

StartER fait le choix délibéré de rester agnostique en matière de CSS. Au lieu de vous imposer un framework complexe (comme Tailwind, Sass ou du CSS-in-JS), StartER propose une **stratégie de mise en forme en 3 niveaux** qui démarre sans aucune configuration et évolue selon les besoins de votre projet.

```
┌───────────────────────────────────────────────────────────────────────────┐
│ Niveau 1 : HTML sémantique (Pico CSS via CDN dans index.html)             │
│ └── Style automatique pour <article>, <header>, <nav>, <button>, etc.     │
├───────────────────────────────────────────────────────────────────────────┤
│ Niveau 2 : Personnalisation globale du thème (src/react/index.css)        │
│ └── Surcharge des variables CSS comme --pico-primary, --pico-font-family  │
├───────────────────────────────────────────────────────────────────────────┤
│ Niveau 3 : CSS par composant (Imports CSS natifs avec Vite)               │
│ └── Import direct de styles spécifiques (import "./ItemCard.css")         │
└───────────────────────────────────────────────────────────────────────────┘
```

## Niveau 1 : HTML sémantique avec Pico CSS

StartER inclut [Pico CSS](https://picocss.com/) via CDN dans `index.html`. Pico est un **framework CSS "classless"** : il applique automatiquement des styles élégants aux éléments sémantiques HTML5 sans vous obliger à ajouter des classes utilitaires.

### Comment l'utiliser

Écrivez simplement des balises HTML standards dans vos composants React :

```tsx
function ItemCard({ title, content }: { title: string; content: string }) {
  return (
    <article>
      <header>
        <h3>{title}</h3>
      </header>
      <p>{content}</p>
      <footer>
        <button type="button">En savoir plus</button>
      </footer>
    </article>
  );
}
```

Pico applique automatiquement un espacement propre, une typographie soignée, des bordures de cartes et des effets au survol.

### Éléments sémantiques courants

- **Mise en page et structure** : `<header>`, `<main>`, `<footer>`, `<nav>`, `<article>`, `<aside>`, `<section>`
- **Formulaires et champs** : `<form>`, `<input>`, `<select>`, `<textarea>`, `<button>`, `<fieldset>`, `<label>`
- **Boîtes de dialogue** : `<dialog>`
- **Tableaux et listes** : `<table>`, `<ul>`, `<ol>`, `<dl>`

## Niveau 2 : Personnalisation globale du thème

Pour modifier la couleur principale, la police ou les angles arrondis de votre application, éditez `src/react/index.css`.

Pico CSS s'appuie sur des variables CSS natives définies sur le sélecteur `:root` :

```css
/* src/react/index.css */

:root {
  /* Couleur principale de marque (boutons, liens actifs, accents) */
  --pico-primary: #6366f1;
  --pico-primary-background: #6366f1;
  --pico-primary-underline: rgba(99, 102, 241, 0.5);

  /* Typographie */
  --pico-font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;

  /* Géométrie */
  --pico-border-radius: 0.5rem;
}
```

> [!TIP]
> Consultez la [documentation de la palette de couleurs de Pico CSS](https://picocss.com/docs/colors) pour la liste complète des variables personnalisables.

### Mode sombre et changement de thème

Pico CSS gère le mode sombre nativement, sans aucune configuration supplémentaire.

#### 1. Préférence automatique du système
Par défaut, Pico détecte et s'adapte automatiquement à la préférence de mode sombre/clair du système d'exploitation de l'utilisateur (`prefers-color-scheme`).

#### 2. Forcer le thème clair ou sombre
Pour forcer un thème spécifique globalement, définissez l'attribut `data-theme` sur l'élément `<html>` dans `index.html` :

```html
<!-- Forcer le mode sombre -->
<html data-theme="dark">

<!-- Forcer le mode clair -->
<html data-theme="light">
```

#### 3. Composant React de bascule de thème
Pour permettre aux utilisateurs de basculer dynamiquement de thème dans React :

```tsx
export function ThemeToggle() {
  const toggle = () => {
    const html = document.documentElement;
    const current = html.getAttribute("data-theme");
    html.setAttribute("data-theme", current === "dark" ? "light" : "dark");
  };

  return (
    <button type="button" onClick={toggle} className="secondary outline">
      Changer de thème
    </button>
  );
}
```

## Niveau 3 : CSS par composant avec Vite

Lorsqu'un composant React nécessite un style spécifique non couvert par Pico, créez un fichier `.css` à côté de votre composant. Vite gère nativement l'importation de fichiers CSS au sein des composants React, sans configuration supplémentaire.

### Exemple

1. Créez `src/react/components/item/ItemCard.css` :

```css
.item-badge {
  display: inline-block;
  padding: 0.25rem 0.5rem;
  font-size: 0.75rem;
  font-weight: 600;
  color: var(--pico-primary-inverse);
  background-color: var(--pico-primary);
  border-radius: var(--pico-border-radius);
}
```

2. Importez-le dans `src/react/components/item/ItemCard.tsx` :

```tsx
import "./ItemCard.css";

export function ItemCard() {
  return <span className="item-badge">En vedette</span>;
}
```

## Optionnel : Ajouter Tailwind CSS

Si vous préférez une approche utilitaire avec Tailwind CSS, l'installation prend quelques secondes grâce à Vite :

### Étape 1 : Installer Tailwind et son plugin Vite

```bash
npm install -D tailwindcss @tailwindcss/vite
```

### Étape 2 : Ajouter le plugin à `vite.config.ts`

```typescript
// vite.config.ts
import tailwindcss from "@tailwindcss/vite";
import react from "@vitejs/plugin-react";
import { defineConfig, loadEnv } from "vite";

export default defineConfig(({ mode }) => ({
  plugins: [react(), tailwindcss()],
  // ...
}));
```

### Étape 3 : Importer Tailwind dans `src/react/index.css`

Ajoutez cette ligne au début de `src/react/index.css` :

```css
@import "tailwindcss";
```

Vite compilera automatiquement Tailwind CSS lors du développement et lors du build de production. Tailwind détecte tout seul les classes utilisées dans vos fichiers : il n'y a aucun fichier de configuration à écrire.

> [!IMPORTANT]
> Tailwind place ses utilitaires dans des couches de cascade CSS, et les styles hors couche l'emportent toujours sur ceux en couche. Pico CSS n'utilise pas de couches : il écrase donc Tailwind sur tous les éléments qu'il met en forme (`button`, `input`, `h1`...). Pour mettre en forme votre application avec Tailwind, retirez le `<link>` de Pico et le bloc `<style>` de `index.html`.

## Voir aussi

- [[Structure des répertoires|structure-des-répertoires-fr-FR]]
- [[Composants et hooks React|composants-et-hooks-react-fr-FR]]
- [[Glossaire technique|glossaire-technique-fr-FR]]
