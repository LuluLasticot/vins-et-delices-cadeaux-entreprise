# Vins et Délices — Plateforme Cadeaux d'entreprise 2026

Plateforme web de présentation et de simulation pour l'offre « Cadeaux d'entreprise » de **Vins et Délices**, cave à vin et épicerie fine à Saint-Saulve (59880), près de Valenciennes.

Réalisation : **Le Coup de Crayon** — Lucas Souton.

---

## Ce que contient le projet

Un fichier unique, `index.html`, entièrement autonome : aucune dépendance à installer, aucun build, aucune base de données. Les visuels sont encodés en base64 dans le fichier.

### Fonctionnalités

- **Présentation des trois offres** (Duo, Gourmande, Liberté) avec compositions détaillées dépliables
- **Photo dynamique par gamme** — chaque carte affiche la photo du coffret correspondant à la gamme sélectionnée, avec fondu au changement, prévisualisation au survol et retour à la gamme par défaut à la fermeture
- **Simulateur de commande multi-lignes** — panachage libre de plusieurs références, remise de 10 % calculée par référence conformément aux CGV, TVA réelle par produit (les paniers garnis mêlent vin à 20 % et épicerie à 5,5 %), acompte de 30 %
- **Calcul de livraison géolocalisé** — saisie d'adresse avec autocomplétion via l'API Adresse (Base Adresse Nationale), estimation de distance depuis la boutique, détection automatique des zones de gratuité, facturation à 1,50 € HT/km au-delà
- **Récapitulatif imprimable** — feuille propre à en-tête, exportable en PDF par le navigateur
- **Formulaire de demande de devis** connecté à Web3Forms, transportant la composition simulée
- **Bloc juridique intégré** — mentions légales, politique de confidentialité RGPD, CGV B2B, mentions loi Évin

### Contraintes respectées

- Loi Évin : message sanitaire permanent, mention d'interdiction aux mineurs, contenu factuel
- RGPD : consentement explicite, politique de confidentialité, aucun cookie déposé
- CGV B2B : délais de paiement, pénalités de retard, indemnité forfaitaire de recouvrement

---

## Développement

Aucune installation. Ouvrir `index.html` dans un navigateur.

Pour servir localement :

```bash
python3 -m http.server 8000
```

Puis ouvrir http://localhost:8000

> Le calcul de distance et l'envoi du formulaire nécessitent un accès réseau. Ouvert en `file://`, le reste de la page fonctionne normalement.

---

## Déploiement

Hébergé sur Vercel. Site statique, aucune configuration de build : le dépôt est déployé tel quel.

Chaque push sur `main` déclenche un déploiement en production.

---

## À compléter avant mise en production

- [ ] Mentions légales : capital social, TVA intracommunautaire, directeur de publication, licence de débit de boissons, coordonnées de l'hébergeur
- [ ] CGV : délai de règlement du solde, tribunal compétent, délai de réclamation
- [ ] Vérifier la localisation des serveurs Web3Forms (mention de transfert hors UE le cas échéant)
- [ ] Remplacer les visuels restants issus du dépliant (photo d'accueil, remise de coffret, carte cadeau, atelier) par des prises de vue dédiées — *les six photos de coffrets et paniers sont à jour*
- [ ] Confirmer le mode de facturation de la livraison au kilomètre (aller simple ou aller-retour)
- [ ] Brancher une API de calcul d'itinéraire à la place de l'estimation actuelle (distance à vol d'oiseau majorée de 30 %)
- [ ] Relecture juridique par un professionnel

---

## Mentions

L'abus d'alcool est dangereux pour la santé. À consommer avec modération.
La vente de boissons alcooliques à des mineurs de moins de 18 ans est interdite.

EURL VINORISO — 1 bis rue Jean Moulin, 59880 Saint-Saulve — RCS Valenciennes B 980 633 879

---

© Le Coup de Crayon. Tous droits réservés. Dépôt privé.
