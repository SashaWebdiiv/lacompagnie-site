# Export des données et extinction de l'ancien serveur

Le site `lacompagnie.net` est sur Vercel depuis le 2026-12-05. L'ancien serveur physique ne sert plus qu'à :

| Sous-domaine | Service | À garder ? |
| --- | --- | --- |
| `billetterie` | Pretix (billetterie, base PostgreSQL) | **Exporter** (commandes, factures) |
| `statistiques` | Matomo (statistiques de visite, base MariaDB) | **Exporter** (historique) |
| `cotisation` | redirection vers une page PayAsso | Vérifier où ce lien est utilisé |
| `monitoring` | Grafana (surveillance du serveur, base Graphite) | Non : ne sert qu'à surveiller le serveur |
| — | WordPress (ancien site, base MariaDB) | Facultatif : déjà extrait dans `Site Web/extraction/` |

Toutes les commandes ci-dessous se tapent **sur le serveur**, dans un terminal, avec votre compte habituel.
Elles ne font que **lire** et **copier**, sauf mention contraire. `sudo` demande votre mot de passe : tapez-le
dans le terminal du serveur, jamais ailleurs.

Comptez une heure. Rien ne presse : le serveur peut tourner encore quelques semaines sans gêner le nouveau site.

## 1. Faire l'état des lieux

```bash
docker ps --format '{{.Names}}  {{.Image}}'
```
```bash
systemctl list-units --type=service --state=running | grep -i -E 'pretix|postgres|maria|mysql|nginx|apache|grafana|carbon'
```
```bash
df -h
```

- Si `docker ps` liste des conteneurs `pretix`, `postgres`, `matomo` ou `mariadb`, les services tournent **dans Docker** :
  suivre les variantes « Docker » ci-dessous.
- Sinon (`docker` introuvable ou liste vide), ils sont **installés directement** : suivre les commandes principales.
- `df -h` indique la place libre : les exports pèsent en général quelques centaines de Mo.

Créer le dossier d'archive :

```bash
sudo mkdir -p /root/archive-serveur && sudo chmod 700 /root/archive-serveur
```

Toutes les commandes suivantes écrivent dans ce dossier.

## 2. Pretix (billetterie)

### 2a. Exports lisibles, depuis l'interface web

Sur `https://billetterie.lacompagnie.net/control/`, pour **chaque événement** :
*Commandes* → *Exporter* → télécharger au moins :

- **Données de commande** (Excel) ;
- **Liste des participants** (Excel) ;
- **Factures** (archive ZIP de tous les PDF), si des factures ont été émises.

Ces fichiers se relisent sans rien installer. Les ranger dans un dossier `pretix-exports`.

### 2b. Sauvegarde complète (base + fichiers)

Trouver le nom de la base :

```bash
sudo -u postgres psql -l
```

Puis (en remplaçant `pretix` si la base porte un autre nom) :

```bash
sudo -u postgres pg_dump -Fc pretix | sudo tee /root/archive-serveur/pretix.dump > /dev/null
```
```bash
sudo tar czf /root/archive-serveur/pretix-fichiers.tar.gz /etc/pretix /var/pretix/data
```

Si `tar` signale qu'un dossier n'existe pas, chercher le bon emplacement avec
`sudo find / -name pretix.cfg 2>/dev/null` (configuration) et `sudo find / -type d -name media -path '*pretix*' 2>/dev/null` (fichiers).

Variante Docker : remplacer la première commande par
`docker exec <conteneur_postgres> pg_dump -U pretix -Fc pretix | sudo tee /root/archive-serveur/pretix.dump > /dev/null`
et chercher le dossier de données avec `docker inspect <conteneur_pretix> | grep -A3 Mounts`.

## 3. Matomo (statistiques)

### 3a. Rapports lisibles, depuis l'interface web

Sur `https://statistiques.lacompagnie.net`, choisir la période **Année** pour chaque année d'historique, puis
exporter (icône d'export sous chaque rapport, format CSV ou PDF) au minimum :

- *Visiteurs* → *Vue d'ensemble* ;
- *Comportement* → *Pages* ;
- *Acquisition* → *Vue d'ensemble*.

Ces chiffres serviront de point de comparaison avec GA4.

### 3b. Sauvegarde complète (base + configuration)

```bash
sudo mysql -e 'SHOW DATABASES;'
```

Puis (en remplaçant `matomo` par le nom affiché) :

```bash
sudo mysqldump --single-transaction matomo | gzip | sudo tee /root/archive-serveur/matomo.sql.gz > /dev/null
```
```bash
sudo find / -name config.ini.php -path '*matomo*' 2>/dev/null
```
```bash
sudo tar czf /root/archive-serveur/matomo-config.tar.gz <dossier_config_trouvé_ci-dessus>
```

Cette base pourra être réimportée plus tard dans un nouveau Matomo (OVH, Matomo Cloud) si vous voulez reprendre l'historique.

Variante Docker : `docker exec -i <conteneur_mariadb> mysqldump -u root -p --single-transaction matomo | gzip | sudo tee /root/archive-serveur/matomo.sql.gz > /dev/null`
(le mot de passe root de la base est demandé).

## 4. WordPress (facultatif)

L'ancien site est déjà extrait dans `Site Web/extraction/`. Pour garder en plus une copie brute :

```bash
sudo mysqldump --single-transaction <base_wordpress> | gzip | sudo tee /root/archive-serveur/wordpress.sql.gz > /dev/null
```

(nom de la base : voir `SHOW DATABASES;` à l'étape 3b).

## 5. Vérifier puis mettre les archives à l'abri

```bash
sudo ls -lh /root/archive-serveur
```
```bash
sudo gzip -t /root/archive-serveur/matomo.sql.gz && echo "Matomo OK"
```
```bash
sudo pg_restore -l /root/archive-serveur/pretix.dump | head -5
```

Aucun fichier ne doit faire 0 octet, et les deux tests ne doivent afficher aucune erreur.

Copier ensuite le dossier `/root/archive-serveur` et les exports des étapes 2a et 3a à **deux endroits** :
le NAS Taranis **et** pCloud.

- Ces archives contiennent des **données personnelles** (noms, e-mails des acheteurs et des adhérents) et le fichier
  de configuration de Matomo contient des mots de passe : dossier **privé**, non partagé (pCloud Crypto si disponible).
- Les commandes et factures sont des pièces comptables : les garder **10 ans**. Le reste (statistiques, participants)
  peut être supprimé quand il ne sert plus.

## 6. Avant de couper : ce qui pointe encore vers le serveur

1. **Site** : la FAQ de la Billetterie contient un lien Pretix « renvoyer votre commande ». À retirer (ou remplacer par
   HelloAsso) avant l'extinction, dans `src/data/billetterie.ts`.
2. **`cotisation.lacompagnie.net`** redirige aujourd'hui vers une page PayAsso de **démonstration**. Si ce lien figure sur
   des flyers, des mails ou des réseaux sociaux, décider où il doit mener (HelloAsso, page Contact…) : on peut le recréer
   en redirection sur Vercel, sans serveur.
3. **`billetterie.lacompagnie.net`** : même chose s'il a été diffusé. Il peut rediriger vers `lacompagnie.net/billetterie/`
   via Vercel.

## 7. Nettoyer Cloudflare

*DNS* → *Records* : supprimer `billetterie`, `statistiques`, `cotisation`, `monitoring`, puis `ddns` (A vers l'adresse du
serveur). Sauf si l'étape 6 a prévu une redirection pour `billetterie` ou `cotisation` : dans ce cas, les remplacer par
les enregistrements que donnera Vercel.

**Ne pas toucher** : `lacompagnie.net` (A Vercel), `www`, `static`, `send`, `rsend`, `resend._domainkey`, les MX et TXT
(mails OVH, Google, Microsoft) et les `_acme-challenge`.

## 8. Fermer les services et comptes liés au serveur

- **AnyDesk** et **Hamachi** : désinstaller (accès à distance au serveur, plus utiles).
- **hCaptcha** : supprimer le site (le nouveau formulaire n'utilise plus de captcha).
- **MaxMind** (géolocalisation pour Matomo) : supprimer le compte ou la clé de licence.
- **Abonnements** propres au serveur (nom de domaine dynamique, sauvegardes Infomaniak, etc.) : résilier ceux qui ne
  servent qu'au serveur. Garder **OVH** (domaine et mails), **Cloudflare**, **Vercel**, **Resend**, **GitHub**, **pCloud**.
- **Mots de passe** du serveur (root, bases de données, Grafana) : les supprimer du gestionnaire de mots de passe une
  fois le serveur effacé.

## 9. Effacer et éteindre

Une fois les archives vérifiées **et** copiées à deux endroits :

1. Éteindre le serveur et attendre **une à deux semaines** : si quelqu'un réclame quelque chose, il est encore temps.
2. Puis effacer les disques avant de donner, vendre ou jeter la machine : démarrer sur une clé USB (par exemple
   ShredOS ou l'outil d'effacement du fabricant) et effacer chaque disque. Un simple formatage ne suffit pas : les
   données (acheteurs, adhérents) resteraient récupérables.
