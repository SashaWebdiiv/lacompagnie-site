# Bascule de lacompagnie.net vers Vercel

Le DNS reste chez **Cloudflare** : on ne change que les enregistrements du site (`lacompagnie.net` et `www`).
Les mails (OVH), Resend et les sous-domaines encore servis par l'ancien serveur ne bougent pas.

Durée : 15 minutes de manipulation, puis quelques minutes de propagation. Le site peut être
indisponible quelques minutes, le temps que Vercel crée le certificat HTTPS : choisir un moment calme.

## 1. La veille : préparer

1. **Vercel** → projet `lacompagnie-site` → *Settings* → *Domains* → *Add Domain* :
   saisir `lacompagnie.net` et accepter la proposition de rediriger `www.lacompagnie.net` vers
   `lacompagnie.net` (l'ancien site faisait déjà cette redirection).
   Vercel affiche « Invalid Configuration » : c'est normal tant que le DNS n'est pas changé.
2. **Cloudflare** → `lacompagnie.net` → *DNS* → *Records* : faire une **capture d'écran** des
   enregistrements actuels (pour pouvoir revenir en arrière).
3. Regarder le **type** de `statistiques` et `billetterie` dans Cloudflare :
   - **A** avec l'adresse IP du serveur : rien à faire ;
   - **CNAME** vers `lacompagnie.net` : les remplacer **avant la bascule** par un A vers l'adresse IP du serveur
     (celle de l'enregistrement A de `@`, proxy orange conservé). Sinon ils suivraient `lacompagnie.net` vers Vercel
     et Matomo et Pretix deviendraient inaccessibles avant les exports.
4. Repérer le programme d'IP dynamique (DynHost) de l'ancien serveur et **les enregistrements qu'il met à jour**
   (voir « Repérer le DynHost » en bas de page). Au moment de la bascule, il ne doit plus toucher à `@` ni à `www`,
   sinon il peut réécrire l'ancienne adresse par-dessus Vercel. S'il met aussi à jour `statistiques` et
   `billetterie`, le laisser tourner pour eux seuls jusqu'aux exports.

## 2. Le jour J : changer les enregistrements dans Cloudflare

Tous les nouveaux enregistrements sont en **DNS only (nuage gris)**, comme le recommande Vercel.

| Action | Type | Nom | Valeur | Proxy |
| --- | --- | --- | --- | --- |
| Supprimer | A et **AAAA** | `lacompagnie.net` (`@`) | adresses de l'ancien serveur | — |
| Supprimer | A, AAAA ou CNAME | `www` | adresses de l'ancien serveur | — |
| Ajouter | A | `@` | `216.198.79.1` | DNS only |
| Ajouter | A | `@` | `64.29.17.1` | DNS only |
| Ajouter | CNAME | `www` | `e90a83da71022f11.vercel-dns-017.com` | DNS only |

Bien supprimer aussi les **AAAA** (IPv6) : sinon une partie des visiteurs continuerait d'arriver sur l'ancien serveur.
Les valeurs ci-dessus sont celles recommandées par Vercel pour ce projet ; en cas de doute, recopier celles
affichées dans *Settings → Domains*.

**Ne pas toucher :**

- les **MX** `mx3.mail.ovh.net` / `mx4.mail.ovh.net` et le TXT `v=spf1 include:mx.ovh.com ~all` (mails OVH) ;
- `send` et `resend._domainkey` (formulaire de contact, Resend) ;
- les TXT `MS=…` (Microsoft) et `1|www.lacompagnie.net` (OVH) ;
- `statistiques` (Matomo) et `billetterie` (Pretix) : ils restent sur l'ancien serveur jusqu'aux exports.

Juste après : **arrêter DynHost** sur l'ancien serveur, ou le restreindre à `statistiques` et `billetterie`.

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
- Exports Pretix et Matomo, puis suppression de `statistiques` et `billetterie` dans Cloudflare et extinction du serveur.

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
