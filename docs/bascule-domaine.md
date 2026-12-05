# Bascule de lacompagnie.net vers Vercel

Le DNS reste chez **Cloudflare** : on ne change que les enregistrements du site (`lacompagnie.net` et `www`).
Les mails (OVH), Resend et les sous-domaines encore servis par l'ancien serveur ne bougent pas.

Durée : 15 minutes de manipulation, puis quelques minutes de propagation. Le site peut être
indisponible quelques minutes, le temps que Vercel crée le certificat HTTPS : choisir un moment calme.

## 1. La veille : préparer

1. **Vercel** → projet `lacompagnie-site` → *Settings* → *Domains* : `lacompagnie.net` et `www.lacompagnie.net`
   sont ajoutés (fait le 2026-12-05). Vérifier le **sens de la redirection** : c'est `www.lacompagnie.net` qui doit
   rediriger (308) vers `lacompagnie.net`, et `lacompagnie.net` qui doit être relié à *Production*, comme sur
   l'ancien site et comme le déclarent le sitemap et les balises canoniques.
   Vercel affiche « Invalid Configuration » : c'est normal tant que le DNS n'est pas changé.
2. **Cloudflare** → `lacompagnie.net` → *DNS* → *Records* : faire une **capture d'écran** des
   enregistrements actuels (pour pouvoir revenir en arrière).
3. Sous-domaines du serveur : **vérifié le 2026-12-05, rien à faire.** Le serveur est désigné par un seul
   enregistrement, `ddns` (A, DNS only), et tous ses services sont des CNAME vers `ddns.lacompagnie.net`, pas vers
   `lacompagnie.net` : ils ne suivront pas le site vers Vercel.
4. DynHost : **vérifié le 2026-12-05, rien à arrêter.** Aucune mise à jour DNS par l'API dans le journal
   d'audit Cloudflare sur deux mois, et aucun jeton API. Aucun programme ne réécrira donc l'ancienne adresse
   par-dessus Vercel. (Si un programme de ce type apparaît un jour, voir « Repérer le DynHost » en bas de page.)

## 2. Le jour J : changer les enregistrements dans Cloudflare

Seuls deux enregistrements changent. Les nouveaux sont en **DNS only (nuage gris)**, comme le recommande Vercel.

| Action | Type | Nom | Valeur | Proxy |
| --- | --- | --- | --- | --- |
| Supprimer | CNAME | `lacompagnie.net` | `ddns.lacompagnie.net` | — |
| Ajouter | A | `@` | `216.198.79.1` | DNS only |
| Ajouter | A | `@` | `64.29.17.1` | DNS only |
| Modifier | CNAME | `www` | `ddns.lacompagnie.net` → `e90a83da71022f11.vercel-dns-017.com` | Proxied → **DNS only** |

Le CNAME de `lacompagnie.net` doit être supprimé **avant** d'ajouter les A (Cloudflare refuse les deux sur le même nom).
Il n'y a pas d'enregistrement AAAA (IPv6) à supprimer : c'est le proxy orange qui fournissait l'IPv6.
Les valeurs ci-dessus sont celles recommandées par Vercel pour ce projet ; en cas de doute, recopier celles
affichées dans *Settings → Domains*.

**Ne pas toucher :**

- `ddns` (A, adresse du serveur) et les CNAME qui pointent dessus : `billetterie` (Pretix), `statistiques` (Matomo),
  `cotisation`, `monitoring` (Grafana) : ils restent sur l'ancien serveur jusqu'aux exports ;
- `static` (CNAME vers `lacompagnie.pages.dev`, Cloudflare Pages) ;
- `send`, `rsend` et `resend._domainkey` (formulaire de contact, Resend) ;
- les **MX** `mx3.mail.ovh.net` / `mx4.mail.ovh.net` et le TXT `v=spf1 include:mx.ovh.com ~all` (mails OVH) ;
- les TXT `MS=…` (Microsoft), `1|www.lacompagnie.net` (OVH) et `_acme-challenge` (validation de certificats).

## 3. Vérifier

1. Dans Vercel, les deux domaines passent à « Valid Configuration » (quelques minutes), puis le certificat HTTPS est créé.
2. Ouvrir, en navigation privée :
   - `https://lacompagnie.net/` → nouveau site ;
   - `https://www.lacompagnie.net/` et `http://lacompagnie.net/` → redirigés vers `https://lacompagnie.net/` ;
   - `https://lacompagnie.net/login/` → redirigé vers l'accueil ;
   - `https://lacompagnie.net/n-importe-quoi/` → page « La page ne peut pas être trouvée. ».
3. Envoyer un message de test depuis la page Contact.
4. Envoyer un mail à `hello@lacompagnie.net` depuis une autre adresse : il doit toujours arriver (mails OVH intacts).

Le site sur `lacompagnie.net` est indexable ; seules les adresses `*.vercel.app` gardent l'en-tête `noindex`.

## 4. En cas de problème : revenir en arrière

Supprimer les enregistrements ajoutés à l'étape 2 et recréer ceux de la capture d'écran (avec le proxy
orange s'ils l'avaient). L'ancien site revient en quelques minutes.

## 5. Ensuite

- Google Analytics 4 et Search Console (voir `src/data/site.ts`, objet `mesure`).
- Exports Pretix et Matomo, puis suppression dans Cloudflare de `ddns` et des CNAME qui pointent dessus (`statistiques`, `billetterie`, `cotisation`, `monitoring`), et extinction du serveur.

## Repérer le DynHost

Le DNS est servi par Cloudflare : le DynHost d'OVH (onglet *DynHost* du domaine dans l'espace client OVH) n'a
**aucun effet** tant que le domaine utilise les serveurs DNS de Cloudflare. Ce qui compte, c'est le programme qui
met à jour Cloudflare. Trois endroits où le chercher :

1. **Cloudflare** :
   - *Gérer le compte* → *Journaux d'audit* : des modifications régulières d'un enregistrement A par l'API indiquent
     l'enregistrement mis à jour ;
   - *Mon profil* → *Jetons API* : le jeton utilisé par le programme, avec sa date de dernière utilisation.
     Révoquer ce jeton arrête le programme à coup sûr.
2. **La box internet** : beaucoup de box et de routeurs ont un client « DynDNS / DNS dynamique » intégré
   (souvent dans *Réseau* ou *NAT/PAT*).
3. **Le serveur** (Linux), en lecture seule :
   - `cat /etc/ddclient.conf` (ddclient, le plus courant) ;
   - `crontab -l` et `sudo crontab -l`, puis `ls /etc/cron.d` (script lancé à intervalles réguliers) ;
   - `systemctl list-timers` (tâches planifiées systemd) ;
   - `docker ps` (conteneurs comme `cloudflare-ddns`).

   Sous Windows : le Planificateur de tâches et la liste des services.
