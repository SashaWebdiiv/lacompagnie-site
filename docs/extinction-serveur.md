# Fermeture de l'ancien serveur

Le site `lacompagnie.net` est sur Vercel depuis le 2026-12-05. L'ancien serveur physique (à Lille) ne sert plus qu'à
des services abandonnés :

| Sous-domaine | Service |
| --- | --- |
| `billetterie` | Pretix (ancienne billetterie, remplacée par HelloAsso) |
| `statistiques` | Matomo (remplacé par Google Analytics 4) |
| `cotisation` | redirection vers une page PayAsso de démonstration |
| `monitoring` | Grafana (surveillance du serveur) |
| — | WordPress (ancien site, déjà extrait dans `Site Web/extraction/`) |

**Décision du 2026-12-05 : aucun export.** Les données Pretix et Matomo ne sont pas conservées. Les paiements des
billets passaient par Stripe, dont le tableau de bord garde l'historique des transactions.

Rien ne se fait sur le serveur lui-même : tout passe par Cloudflare et les comptes en ligne, sauf l'effacement des
disques, qui demande quelqu'un sur place.

## 1. Site (fait)

Le lien Pretix « renvoyer votre commande » a été retiré de la FAQ de la Billetterie (`src/data/billetterie.ts`).

## 2. Cloudflare : couper l'accès au serveur

*DNS* → *Records* : supprimer `billetterie`, `statistiques`, `cotisation`, `monitoring`, puis `ddns` (A vers l'adresse
du serveur).

**Ne pas toucher** : `lacompagnie.net` (A Vercel), `www`, `static`, `send`, `rsend`, `resend._domainkey`, les MX et TXT
(mails OVH, Google, Microsoft) et les `_acme-challenge`.

Les services du serveur ne sont alors plus joignables par leurs adresses. Le nouveau site n'est pas concerné.

## 3. Fermer les comptes liés au serveur

- **hCaptcha** : supprimer le site (le nouveau formulaire n'utilise plus de captcha).
- **MaxMind** (géolocalisation pour Matomo) : supprimer le compte ou la clé de licence.
- **AnyDesk** et **Hamachi** : désinstaller de vos ordinateurs et retirer le serveur de vos comptes.
- **Abonnements** propres au serveur (nom de domaine dynamique, sauvegardes, etc.) : résilier. Garder **OVH** (domaine
  et mails), **Cloudflare**, **Vercel**, **Resend**, **GitHub**, **pCloud**.
- **Mots de passe** du serveur (root, bases de données, Grafana) : les supprimer du gestionnaire de mots de passe une
  fois le serveur effacé.

## 4. Éteindre et effacer, sur place

À faire par vous à votre retour, ou par une personne de confiance à Lille. Jusque-là, le serveur peut rester allumé :
il n'est plus relié à aucune adresse du site.

1. Éteindre la machine.
2. Effacer les disques avant de la donner, la vendre ou la jeter : démarrer sur une clé USB (par exemple ShredOS ou
   l'outil d'effacement du fabricant) et effacer chaque disque. Un simple formatage ne suffit pas : les données
   (acheteurs, adhérents, mots de passe) resteraient récupérables.
