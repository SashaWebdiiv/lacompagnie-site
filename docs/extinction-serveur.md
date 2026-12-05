# Export des données et extinction de l'ancien serveur

Le site `lacompagnie.net` est sur Vercel depuis le 2026-12-05. L'ancien serveur physique ne sert plus qu'à :

| Sous-domaine | Service | À garder ? |
| --- | --- | --- |
| `billetterie` | Pretix (billetterie, base PostgreSQL) | **Exporter** (commandes, factures) |
| `statistiques` | Matomo (statistiques de visite, base MariaDB) | **Exporter** (historique) |
| `cotisation` | redirection vers une page PayAsso | Vérifier où ce lien est utilisé |
| `monitoring` | Grafana (surveillance du serveur, base Graphite) | Non : ne sert qu'à surveiller le serveur |
| — | WordPress (ancien site, base MariaDB) | Facultatif : déjà extrait dans `Site Web/extraction/` |

Toutes les commandes ci-dessous se tapent **sur le serveur**, dans un terminal (à distance, voir ci-dessous), avec
votre compte habituel. Elles ne font que **lire** et **copier**, sauf mention contraire. `sudo` demande votre mot de
passe : tapez-le dans le terminal du serveur, jamais ailleurs.

Comptez une heure. Rien ne presse : le serveur peut tourner encore quelques semaines sans gêner le nouveau site.

## Travailler à distance (serveur à Lille)

Tout se fait depuis l'étranger, sauf l'effacement final des disques (étape 9).

- **Exports par le navigateur (étapes 2a et 3a)** : aucune commande, depuis n'importe quel ordinateur. Ce sont les plus
  importants (commandes, factures) : les faire **en premier**. Ils suffisent si l'accès au terminal ne fonctionne pas.
- **Commandes (étapes 1 à 5)** : par SSH à travers Hamachi, ou dans un terminal ouvert par AnyDesk. Tester l'accès avant
  de commencer. Personne ne pouvant redémarrer la machine sur place, éviter tout ce qui couperait la connexion : ne pas
  redémarrer, ne toucher ni au réseau ni au pare-feu, et **garder AnyDesk et Hamachi sur le serveur jusqu'à la fin**.
- **Rapatrier les archives** : elles sont créées sur le serveur. Les regrouper dans un fichier lisible par votre compte :

  ```bash
  sudo tar cf ~/archive-serveur.tar -C /root archive-serveur && sudo chown "$USER" ~/archive-serveur.tar
  ```

  puis le télécharger (transfert de fichiers d'AnyDesk, ou `scp` à travers Hamachi). Quelques centaines de Mo en
  général. Une fois la copie vérifiée sur votre ordinateur, supprimer ce fichier du serveur : `rm ~/archive-serveur.tar`.
- **Éteindre en dernier** : une machine éteinte à distance ne se rallume pas toute seule. On coupe donc d'abord l'accès
  public dans Cloudflare (réversible en un clic), on attend, et on n'éteint qu'à la fin (étape 9).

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
serveur). Si vous vous connectez au serveur avec l'adresse `ddns.lacompagnie.net` (SSH par exemple), garder `ddns`
jusqu'à l'extinction. AnyDesk et Hamachi n'en dépendent pas. Sauf si l'étape 6 a prévu une redirection pour `billetterie` ou `cotisation` : dans ce cas, les remplacer par
les enregistrements que donnera Vercel.

**Ne pas toucher** : `lacompagnie.net` (A Vercel), `www`, `static`, `send`, `rsend`, `resend._domainkey`, les MX et TXT
(mails OVH, Google, Microsoft) et les `_acme-challenge`.

## 8. Fermer les services et comptes liés au serveur

- **AnyDesk** et **Hamachi** : **seulement après l'extinction** (étape 9), car ce sont vos seuls accès au serveur.
  Les désinstaller alors de votre ordinateur et retirer le serveur de vos comptes. Inutile de les enlever du serveur :
  ses disques seront effacés.
- **hCaptcha** : supprimer le site (le nouveau formulaire n'utilise plus de captcha).
- **MaxMind** (géolocalisation pour Matomo) : supprimer le compte ou la clé de licence.
- **Abonnements** propres au serveur (nom de domaine dynamique, sauvegardes Infomaniak, etc.) : résilier ceux qui ne
  servent qu'au serveur. Garder **OVH** (domaine et mails), **Cloudflare**, **Vercel**, **Resend**, **GitHub**, **pCloud**.
- **Mots de passe** du serveur (root, bases de données, Grafana) : les supprimer du gestionnaire de mots de passe une
  fois le serveur effacé.

## 9. Couper, attendre, éteindre, effacer

Une fois les archives vérifiées **et** copiées à deux endroits :

1. **Couper** : faire l'étape 7 (Cloudflare). Les services ne sont plus joignables, mais le serveur reste allumé et
   vous y avez toujours accès. Si quelqu'un réclame quelque chose, recréer l'enregistrement suffit.
2. **Attendre une à deux semaines.**
3. **Facultatif, à distance** : supprimer les données personnelles du serveur, pour qu'il n'en reste plus en attendant
   l'effacement des disques. **Irréversible** : seulement si les archives sont bien à deux endroits.

   ```bash
   sudo -u postgres dropdb pretix
   ```
   ```bash
   sudo mysql -e 'DROP DATABASE matomo;'
   ```

   (avec les noms de bases relevés aux étapes 2b et 3b ; idem pour la base WordPress si vous le souhaitez).
4. **Éteindre** : `sudo shutdown -h now`. La connexion se coupe : c'est normal, et définitif sans intervention sur place.
   Puis fermer AnyDesk et Hamachi (étape 8).
5. **Effacer les disques**, sur place (vous à votre retour, ou une personne de confiance à Lille), avant de donner,
   vendre ou jeter la machine : démarrer sur une clé USB (par exemple ShredOS ou l'outil d'effacement du fabricant) et
   effacer chaque disque. Un simple formatage ne suffit pas : les données resteraient récupérables. En attendant, la
   machine éteinte peut rester où elle est.
