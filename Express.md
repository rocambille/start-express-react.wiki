Express est un framework web minimaliste et versatile. Dans StartER, Express sert de support pour créer une API web.

```js
import express from "express";

const app = express();
const port = 5173;

app.get("/api", (req, res) => {
  res.send("hello, world!");
});

app.listen(port, () => {
  console.info(`Listening on http://localhost:${port}`);
});
```

## Créer des routes

## Faire un module

### Convertir des paramètres

### Valider les entrées

Voir aussi :

* [[Database]]