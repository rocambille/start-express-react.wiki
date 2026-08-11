**Résumé** : Un serveur HTTP ne peut pas envoyer de données au navigateur de sa propre initiative : les requêtes partent toujours du client. Le long polling est la première technique qui donne l'illusion de mises à jour initiées par le serveur, en maintenant les requêtes ouvertes jusqu'à ce que des données soient disponibles, plutôt qu'en répondant immédiatement avec un résultat vide.

**Ce que vous apprendrez :**
- Pourquoi interroger le serveur sur intervalle fixe gaspille des ressources
- Comment fonctionne le long polling et comment l'implémenter dans Express
- Comment écrire un client qui se reconnecte automatiquement
- Quelle limitation motive la technique suivante (SSE)

---

*Partie 1 d'une série en trois parties. Suite : [[Temps réel 2 : SSE|temps-réel-2-sse-fr-FR]]*

---

## Le problème : HTTP est un protocole à sens unique

Un navigateur apprend l'existence de nouvelles données de deux façons : soit l'utilisateur déclenche une action (navigation, soumission de formulaire), soit l'application interroge le serveur périodiquement. L'interrogation sur intervalle est un point de départ possible :

```typescript
// Code côté client : interrogation toutes les 3 secondes
setInterval(async () => {
  const response = await fetch("/api/notifications/count");
  const { count } = await response.json();
  setCount(count);
}, 3_000);
```

Cela fonctionne, mais chaque appel HTTP ouvre une nouvelle connexion TCP, envoie des en-têtes HTTP complets, et reçoit une réponse qui dit la plupart du temps "rien de nouveau". Sous charge réelle, le coût est lourd de tous les côtés.

## Le long polling

Le long polling échange l'ouverture répétée de connexions contre le maintien d'une seule connexion ouverte. Au lieu de répondre immédiatement, le serveur garde la requête en attente jusqu'à ce qu'il ait quelque chose à dire, puis répond et ferme la connexion. Le client se reconnecte immédiatement après avoir reçu la réponse.

```
Client                    Serveur
  |--- GET /poll ---------->|
  |                         | (en attente de données...)
  |                         | (en attente de données...)
  |                         | (nouvelle notification)
  |<-- 200 { count: 3 } ----|
  |--- GET /poll ---------->|  (reconnexion immédiate)
  |                         |
```

Le serveur a besoin d'un moyen de signaler aux gestionnaires en attente quand de nouvelles données arrivent. Un `EventEmitter` Node.js est une approche pour un serveur mono-processus :

```typescript
// src/express/helpers/notificationEmitter.ts
import { EventEmitter } from "node:events";

export const notificationEmitter = new EventEmitter();
```

Le gestionnaire de poll s'abonne à cet émetteur et répond dès qu'un événement se déclenche. Un timeout empêche la connexion de rester ouverte indéfiniment (les proxies et load balancers ferment les connexions inactives après 30 à 90 secondes) :

```typescript
import type { RequestHandler } from "express";
import { notificationEmitter } from "../../helpers/notificationEmitter";

const pollNotifications: RequestHandler = (req, res) => {
  const timeout = setTimeout(() => {
    res.sendStatus(204); // rien de nouveau : le client devra se reconnecter
  }, 25_000);

  const onUpdate = (count: number) => {
    clearTimeout(timeout);
    res.json({ count });
  };

  notificationEmitter.once("update", onUpdate);

  req.on("close", () => {
    clearTimeout(timeout);
    notificationEmitter.removeListener("update", onUpdate);
  });
};
```

Toute action qui produit une notification émet l'événement :

```typescript
import { notificationEmitter } from "../../helpers/notificationEmitter";

// Dans un gestionnaire d'action qui crée un nouveau message, par exemple :
notificationEmitter.emit("update", newCount);
```

La déclaration de la route est standard :

```typescript
router.get("/api/notifications/poll", authActions.verifyAccessToken, notificationActions.pollNotifications);
```

## Implémentation côté client

Le client se reconnecte immédiatement après chaque réponse, qu'elle contienne des données ou un timeout 204 :

```typescript
async function poll(signal: AbortSignal, onUpdate: (count: number) => void) {
  while (!signal.aborted) {
    try {
      const response = await fetch("/api/notifications/poll", { signal });

      if (response.status === 200) {
        const { count } = await response.json();
        onUpdate(count);
      }
      // 204 ou tout autre statut : simplement se reconnecter
    } catch {
      // fetch interrompu lors du démontage : arrêter la boucle
      break;
    }
  }
}
```

Dans un composant React, le câblage se fait dans un `useEffect` :

```tsx
const [count, setCount] = useState(0);

useEffect(() => {
  const controller = new AbortController();
  poll(controller.signal, setCount);
  return () => controller.abort();
}, []);
```

## CSRF

L'endpoint de poll est une requête `GET`. Le middleware CSRF ignore les méthodes sûres (`GET`, `HEAD`, `OPTIONS`), donc aucun en-tête `X-CSRF-Token` n'est nécessaire.

## Limitations

Le long polling fonctionne dans les contraintes du HTTP standard :

- **Ouvertures de connexions répétées** : chaque mise à jour ferme la connexion et en ouvre une nouvelle. Sous haute fréquence de messages, le coût reste similaire à une interrogation classique.
- **Limite de montée en charge** : l'`EventEmitter` est en mémoire, dans le processus courant. Si le serveur tourne en plusieurs processus ou machines, un émetteur d'un processus ne peut pas réveiller un gestionnaire d'un autre. Un courtier de messages (Redis pub/sub, etc.) est alors nécessaire (hors du cadre de ce tutoriel).
- **Sens unique** : le serveur envoie des données au client en répondant à sa requête. Le client ne peut pas utiliser la même connexion pour envoyer des données au serveur simultanément.

C'est le problème des reconnexions répétées que la technique suivante résout.

## Voir aussi

* [[Temps réel 2 : SSE|temps-réel-2-sse-fr-FR]] : une connexion persistante, sans reconnexion
* [[Temps réel 3 : WebSockets|temps-réel-3-websockets-fr-FR]] : communication bidirectionnelle
* [[API Express et validation|api-express-et-validation-fr-FR]]
* [[Contrats et vérification|contrats-et-vérification-fr-FR]]
