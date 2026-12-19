# Vaultwarden sur Internet avec Cloudflare Tunnel, sur TrueNAS

[English below](#english)

Suite de [vaultwarden-caddy](../vaultwarden-caddy/) : Vaultwarden reste accessible en local par Caddy, et devient accessible depuis Internet en HTTPS, sans ouvrir de port sur le routeur.

## Avant de commencer

- L'app `vaultwarden` du dossier [vaultwarden-caddy](../vaultwarden-caddy/) est installée et ton compte est déjà créé (ici, `SIGNUPS_ALLOWED` est à `"false"`).
- Tu as un nom de domaine géré par Cloudflare, au statut **Active**.

## 1. Créer le tunnel

Dans Cloudflare : **Networking > Tunnels > Create Tunnel**, donne un nom, puis choisis **Docker**. Dans la commande affichée, garde seulement la longue chaîne après `--token` : c'est ton jeton. Traite-le comme un mot de passe.

## 2. Créer le fichier `.env` sur le NAS

Dans TrueNAS, **System > Shell** :

```
sudo nano /mnt/tank/vaultwarden/.env
```

Colle le contenu de [env.exemple](env.exemple) et remplace les deux valeurs : `TUNNEL_TOKEN` (sans guillemets ni espaces) et `DOMAIN` (ton adresse publique). Enregistre, puis protège le fichier :

```
sudo chmod 600 /mnt/tank/vaultwarden/.env
```

Ne publie jamais ce fichier `.env`.

## 3. Modifier l'app

Dans [compose.yaml](compose.yaml), adapte :

- `truenas.local` : le nom de ton NAS (dans le Caddyfile) ;
- `TZ` : ton fuseau horaire ;
- `/mnt/tank/...` : si ton pool ne s'appelle pas `tank`.

Puis **Apps > vaultwarden > Edit**, remplace le contenu par celui de `compose.yaml` et clique sur **Save**. Dans Cloudflare, le tunnel doit passer au statut **Healthy**.

## 4. Publier Vaultwarden

Dans le tunnel : **Add route > Published application**, choisis le sous-domaine (par exemple `vault`) et ton domaine, les mêmes que dans `DOMAIN`. Dans **Service URL**, écris :

```
http://vaultwarden:80
```

Ouvre ensuite ton adresse publique : Vaultwarden répond en HTTPS.

---

## English

Follow-up to [vaultwarden-caddy](../vaultwarden-caddy/): Vaultwarden stays available locally through Caddy and becomes reachable from the Internet over HTTPS, without opening a port on your router.

**Before you start:** the `vaultwarden` app from [vaultwarden-caddy](../vaultwarden-caddy/) is installed, your account already exists (`SIGNUPS_ALLOWED` is `"false"` here), and you have a domain managed by Cloudflare with the **Active** status.

1. **Create the tunnel:** in Cloudflare, **Networking > Tunnels > Create Tunnel**, name it, then choose **Docker**. Keep only the long string after `--token`: that is your token. Treat it like a password.
2. **Create the `.env` file:** in TrueNAS, **System > Shell**, run `sudo nano /mnt/tank/vaultwarden/.env`, paste [env.exemple](env.exemple) and replace `TUNNEL_TOKEN` (no quotes or spaces) and `DOMAIN` (your public address). Save, then run `sudo chmod 600 /mnt/tank/vaultwarden/.env`. Never publish this file.
3. **Edit the app:** in [compose.yaml](compose.yaml), adjust `truenas.local` (in the Caddyfile), `TZ`, and the `/mnt/tank/...` paths if your pool has another name. Then **Apps > vaultwarden > Edit**, replace the content with `compose.yaml` and click **Save**. The tunnel should become **Healthy** in Cloudflare.
4. **Publish Vaultwarden:** in the tunnel, **Add route > Published application**, pick the subdomain (for example `vault`) and your domain, matching `DOMAIN`. Set **Service URL** to `http://vaultwarden:80`, then open your public address.
