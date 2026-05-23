# todo-vue

Mini Todo App Vue 3 + TypeScript + Vite + Pinia + Vue Router + json-server.

## Installation

```sh
npm install
```

## Lancer le projet

Terminal 1:

```sh
npm run dev
```

Terminal 2:

```sh
npm run serve:api
```

## Structure finale

```
todo-vue/
  src/
    App.vue
    main.ts
    router/
      index.ts
    stores/
      tasks.ts
    views/
      HomeView.vue
      TaskView.vue
      AboutView.vue
    components/
      TodoItem.vue
  db.json
```

## Concepts React ↔ Vue comparés

### Q1 : `.vue` vs `.tsx`
- Vue `.vue` sépare les sections `script`, `template`, `style`. C’est plus lisible pour un composant complet.
- React `.tsx` mélange JSX + logique + styles, ce qui peut être plus puissant mais moins structuré.
- Avantage Vue : meilleur découpage clair des responsabilités. Inconvénient : format spécifique à apprendre.
- Avantage React : tout est JavaScript/TS natif, moins de surcouche syntaxique.

### Q2 : Pourquoi React n’a pas de `v-model` natif ?
React préfère un flux de données unidirectionnel où l’état est contrôlé explicitement. `v-model` est une abstraction de liaison bidirectionnelle qui masque l’événement `onChange` et la mise à jour de l’état, donc React laisse le développeur gérer la synchronisation manuellement.

### Q3 : Pourquoi `tasks.value.push(data)` fonctionne en Vue ?
Vue utilise un `Proxy` pour rendre les objets réactifs. Quand on modifie `tasks.value` ou appelle `push()`, le proxy détecte le changement et déclenche la mise à jour. React n’utilise pas de proxy pour l’état local, donc il faut remplacer l’objet/array par une nouvelle référence pour que React détecte la modification.

### Q4 : `onMounted()` vs `useEffect(() => ..., [])`
- `onMounted()` est plus lisible : le nom décrit directement le moment du cycle de vie.
- React utilise `useEffect` avec un tableau de dépendances parce qu’il gère à la fois le montage, la mise à jour et le nettoyage dans un seul hook. Le tableau indique quand réexécuter l’effet.

### Q5 : Props callback vs événements
- React passe des fonctions comme props (`onDelete={deleteTask}`).
- Vue émet des événements (`@delete="deleteTask"`).
- Le modèle Vue est plus proche du HTML natif car HTML utilise déjà des événements comme `onclick` et `onchange`.

### Q6 : oubli de la callback
- React crash si on appelle `props.onDelete` et qu’elle est `undefined`.
- Vue ignore silencieusement un événement non écouté : `emit('delete')` n’a aucun effet si aucun listener n’est présent.

### Q7 : `useRoute()` / `useRouter()` vs `useParams()` / `useNavigate()`
La logique est très similaire : les deux frameworks exposent un hook pour lire les params et un autre pour naviguer. Ce sont surtout des noms différents et une API adaptée à chaque écosystème.

### Q8 : routes dans un fichier de config
- Vue sépare la configuration de route du JSX/TSX. Cela rend la navigation plus déclarative et centralisée.
- React met souvent les routes dans le rendu JSX, ce qui peut être plus explicite mais aussi plus dispersé.

### Q9 : Redux Toolkit vs Pinia
- Redux Toolkit : `createSlice`, `configureStore`, `Provider`, `useSelector`, `useDispatch`.
- Pinia : `defineStore`, `useTaskStore()`.
- Pinia demande moins de concepts et de boilerplate.

### Q10 : `dispatch()` vs `store.addTask()`
- Pinia est souvent plus intuitif : on appelle directement une méthode sur le store.
- Redux a l’avantage d’être plus explicite et plus prévisible sur les actions, avec un écosystème mature (middleware, DevTools, time-travel). Pinia possède aussi des DevTools, mais Redux reste plus puissant pour les architectures très complexes.

### Q11 : concepts identiques / différents
- IDENTIQUES : state local, boucles, conditionnels, props, router, navigation.
- FONDAMENTALEMENT DIFFÉRENTS : réactivité interne (Vue Proxy vs React immuabilité), two-way binding natif, style des templates (`template` vs JSX), gestion de la composition (Composition API vs hooks).

### Q12 : plus magique ?
Vue est plus « magique » avec `v-model` et les mutations directes. C’est un avantage pour la rapidité de développement, mais cela peut masquer des effets de bord et rendre le flux de données moins explicite.

### Q13 : projet large équipe / e-commerce
- Choix conseillé : React ou Vue selon l’équipe et l’écosystème.
- React est souvent préféré pour des grandes applications avec des équipes larges et des besoins très personnalisés, car son écosystème est très mature.
- Vue reste excellent pour une productivité rapide et une structure plus simple, surtout si l’équipe aime une API plus déclarative.

### Q14 : débutant sans JS framework
- Recommandation : Vue pour commencer, car la syntaxe est souvent plus accessible et le pattern `template + reactive` est proche du HTML.
- React reste un très bon choix aussi, surtout si l’objectif est d’apprendre un écosystème très répandu.

## Commandes utiles

```sh
npm install
npm run dev
npm run serve:api
npm run build
```

## Notes

- Le store Pinia est dans `src/stores/tasks.ts`.
- La route `TaskView` utilise `useRoute()` et `useRouter()`.
- Le composant `TodoItem.vue` utilise `defineProps` et `defineEmits`.
- `db.json` contient les tâches initiales pour `json-server`.
