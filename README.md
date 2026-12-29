# Éconoris — Proxy

Le reverse proxy Traefik du serveur : le seul point d'entrée sur les ports 80 et 443. `econoris-wrapper` le déploie avec le reste de l'écosystème.

Ce dépôt déclare tout ce qui est exposé : les routes, et ce qui leur est commun (HTTPS, certificats Let's Encrypt, options TLS, en-têtes de sécurité et limite de requêtes). Traefik n'a aucun accès à l'API Docker, et les autres dépôts n'ont aucun label Traefik.

# Table des matières

- [Éconoris — Proxy](#éconoris--proxy)
- [Table des matières](#table-des-matières)
- [Structure](#structure)
- [Mettre en service](#mettre-en-service)
- [Domaines](#domaines)
- [Exposer un service](#exposer-un-service)
- [Routes propres à un serveur](#routes-propres-à-un-serveur)
- [Limite de requêtes](#limite-de-requêtes)
- [Mettre à jour Traefik](#mettre-à-jour-traefik)
- [Sécurité](#sécurité)

# Structure

```
econoris-proxy/
├── docker-compose.yml          ← Traefik
├── .env.example                ← domaines et réglages de cette machine
└── dynamic/
    ├── routes.yml              ← routes de l'API, de l'application et du site vitrine
    ├── instance-routes.yml     ← vide ici : routes propres à un serveur
    ├── rate-limit.yml          ← limite de requêtes par IP
    ├── security-headers.yml    ← en-têtes appliqués à toutes les routes
    └── tls.yml                 ← options TLS de toutes les routes
```

# Mettre en service

Il n'y a rien à lancer depuis ce dépôt : tout passe par `econoris-wrapper`, dont le README décrit la mise en service.

Les domaines et `LETSENCRYPT_EMAIL` se règlent dans le `.env` à la racine du wrapper, qui les recopie dans `env/proxy/.env` à chaque déploiement.

Compose crée le réseau `traefik-net` avec IPv6. Sans IPv6 sur ce réseau, Docker relaierait les visiteurs IPv6 en IPv4 et leur adresse serait perdue : ils partageraient tous la même limite de requêtes. Les domaines ont des enregistrements `AAAA`, donc ce cas se produirait réellement.

# Domaines

Les domaines de l'application et de l'API ne sont pas écrits dans les routes : elles servent telles quelles sur n'importe quel serveur. Traefik lit les fichiers de `dynamic/` comme des modèles Go, et y remplace `{{ env "API_DOMAIN" }}` par la variable de son conteneur, que lui donne `docker-compose.yml` :

| Variable | Adresse |
| --- | --- |
| `APP_DOMAIN` | L'application web. |
| `API_DOMAIN` | L'API. |

Le site vitrine fait exception : son domaine est écrit dans `routes.yml`, car ce site n'existe que pour `econoris.fr`. `www.econoris.fr` redirige vers cette adresse.

⚠️ Traefik exécute aussi les accolades doubles écrites dans un commentaire : ne pas y mettre d'exemple.

# Exposer un service

1. Dans le `docker-compose.yml` du dépôt, le service rejoint son propre réseau interne :

    ```yaml
    services:
      econoris-app:
        networks:
          - econoris-app-net

    networks:
      econoris-app-net:
        name: econoris-app-net
        internal: true
    ```

2. Dans `docker-compose.override.yml` du wrapper, Traefik rejoint ce réseau :

    ```yaml
    services:
      traefik:
        networks:
          - econoris-app-net
    ```

3. Dans `docker-compose.yml` de ce dépôt, donner à Traefik la variable de son domaine (`environment`). Puis, dans `dynamic/`, déclarer son routeur et son service. Traefik joint le service par son nom :

    ```yaml
    http:
      routers:
        econoris-app:
          rule: 'Host(`{{ env "APP_DOMAIN" }}`)'
          entryPoints:
            - websecure
          service: econoris-app

      services:
        econoris-app:
          loadBalancer:
            servers:
              - url: "http://econoris-app:8080"
            healthCheck:
              path: /
              interval: 10s
              timeout: 5s
    ```

Il n'y a rien d'autre à déclarer : le certificat `le`, les en-têtes de sécurité et la limite de requêtes s'appliquent par défaut.

⚠️ **Ne pas écrire de clé `tls` dans un routeur.** Traefik n'applique le certificat par défaut qu'aux routes sans aucune configuration TLS : la route servirait un certificat invalide. Si la route doit préciser son TLS, utiliser `tls.certResolver: le`.

**Le service ne publie aucun port.** C'est la responsabilité de chaque dépôt : un port publié contourne Traefik, donc le HTTPS et la limite de requêtes, et Docker l'ouvre même si le pare-feu du serveur le bloque.

Si un service est arrêté, sa route reste déclarée : le visiteur reçoit une erreur `502` ou `503`.

# Routes propres à un serveur

Une route qui n'a de sens que sur un serveur, comme la redirection d'une ancienne adresse, ne va pas dans ce dépôt. Elle s'écrit dans `env/proxy/instance-routes.yml` du wrapper, un fichier privé monté à la place de `dynamic/instance-routes.yml`, qui est vide ici. Par exemple, pour rediriger toutes les pages d'une ancienne adresse vers l'application :

```yaml
http:
  routers:
    former-app:
      rule: "Host(`old.example.com`)"
      entryPoints:
        - websecure
      middlewares:
        - former-app-redirect
      # Nothing is served: the middleware answers with the redirection
      service: noop@internal

  middlewares:
    former-app-redirect:
      redirectRegex:
        regex: '^https?://old\.example\.com/.*'
        replacement: "https://app.example.com/"
        permanent: true
```

La redirection se fait ici et non dans le DNS : le DNS ne fait que diriger le navigateur vers le serveur, c'est Traefik qui doit lui répondre en HTTPS, avec un certificat pour l'ancien domaine. L'enregistrement `A` de l'ancienne adresse doit donc rester en place tant que la redirection est utile.

L'ancienne adresse d'une API se sert au lieu de se rediriger, avec `service: econoris-api` et sans middleware : une redirection perdrait le contenu des requêtes `POST`.

# Limite de requêtes

Chaque adresse IP a droit à **30 requêtes par seconde en continu, avec des pics jusqu'à 150**. Au-delà, Traefik répond `429`. Le compteur est séparé pour chaque route. En IPv6, toutes les adresses d'un même `/64` comptent pour une seule.

Le réglage est dans `dynamic/rate-limit.yml`, où le calcul est expliqué. Une modification part au prochain `deploy.sh` du wrapper, une fois sur `main`.

Un routeur de `dynamic/` peut ajouter une limite plus stricte, par exemple sur la connexion. Une limite plus large que celle-ci n'aurait aucun effet.

# Mettre à jour Traefik

L'image est figée sur une version et un digest, donc **les correctifs de sécurité ne s'installent pas seuls**. Dependabot ([.github/dependabot.yml](.github/dependabot.yml)) vérifie chaque mois les nouvelles versions et ouvre une pull request vers `dev` qui change la version et le digest dans les deux services de `docker-compose.yml`. Traefik publie souvent : pour une faille urgente, suivre [ses releases](https://github.com/traefik/traefik/releases) sans attendre Dependabot.

Pour mettre à jour à la main, changer la version et le digest des deux lignes `image: traefik:…` de `docker-compose.yml`, toujours ensemble. Une fois la mise à jour publiée sur `main`, lancer le `deploy.sh` du wrapper.

# Sécurité

- **Traefik n'a aucun accès à l'API Docker.** Le socket Docker n'est monté dans aucun conteneur. Si Traefik était compromis, il ne pourrait ni lire les variables, les journaux et les fichiers des autres conteneurs, ni agir sur eux.
- **Un conteneur ne peut pas se déclarer une route.** Seules les routes de `dynamic/` exposent un service : une image piégée ne peut ni s'exposer, ni détourner un domaine.
- **Traefik est le seul lien entre les services exposés.** Chacun a son réseau, sans accès à Internet si possible, et aucun ne peut en joindre un autre. Traefik, lui, les atteint tous : un service ne doit donc pas faire confiance à un appel sous prétexte qu'il vient de son réseau, et une base de données n'a jamais sa place sur un réseau de Traefik.
- **Le HSTS couvre les sous-domaines** : un navigateur qui a visité un domaine refusera le HTTP sur tous ses sous-domaines pendant un an. Tout nouveau sous-domaine doit donc être en HTTPS dès le départ.
