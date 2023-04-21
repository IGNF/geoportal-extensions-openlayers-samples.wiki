# Documentation technique

**TODO**

## générer les doclets

```bash
> node build/doclets.js -p . -t src/data/
```
ou 
```bash
> npm run doclets
```

Ce script produit pour chaque contrôle un _json_ décrivant les options et les exemples d'utilisations issus de la **JSDoc** : 
```json
{
    "name": "route",
    "params": [
      {
        "type": {
            "names": ["Object"]
        },
        "description": "route control options",
        "name": "options"
      },
      (...)
    ],
   "examples": [ 
     (...)
   ]
}
```

(...)