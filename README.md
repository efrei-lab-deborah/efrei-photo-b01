# Photo Lab V3 (EFREI)

Travail réalisé par Déborah Dian Goldcher pour le cours Cloud Infrastructure and DevOps (Ali Mokh).
Le code de départ est fourni par le cours.

## Ce que fait l'application

On envoie une photo. L'application crée une miniature, en couleur ou en niveaux de gris, et garde les deux images. Un bouton séparé demande à un modèle d'IA de décrire l'image. Si l'IA ne répond pas, la photo et la miniature restent disponibles.

## Les services Azure utilisés

| Service | Rôle |
| --- | --- |
| Azure Container Apps | Fait tourner l'application |
| Azure Container Registry | Garde les images de conteneur |
| Blob Storage | Garde les photos et les miniatures |
| Cosmos DB | Garde les informations de chaque photo |
| Azure OpenAI | Décrit l'image |

Le stockage, la base, le registre et les identités existent déjà depuis la V1 et la V2. Ce dépôt ne crée que l'application V3.

## La mise en ligne automatique

1. À chaque pull request et à chaque push sur `main`, GitHub lance les tests.
2. Si les tests échouent, rien n'est mis en ligne.
3. Sur `main`, si les tests passent, GitHub se connecte à Azure sans mot de passe (OIDC), fabrique l'image, l'envoie dans le registre et déploie la V3.
4. Un test final envoie une image de test et vérifie qu'elle est bien enregistrée.

## Ce qui a été adapté

Le modèle `infra/azure-v3.json` utilisait des noms fixes pour le conteneur de stockage et la base. Ils sont devenus des paramètres, car mes noms sont différents : `namephotos` et `Database ID photolab`.

## Contenu

- `app/` : l'application, ses tests et le Dockerfile
- `infra/azure-v3.json` : la description de l'application V3 (modèle ARM)
- `tools/` : le script de déploiement et le test final
- `.github/workflows/azure.yml` : la mise en ligne automatique

## Lancer les tests

```bash
cd app
python -m pip install -r requirements-dev.txt
python -m pytest -q
```

Résultat attendu : 14 tests réussis.

Aucun jeton ni aucune clé ne doit être ajouté à ce dépôt.
