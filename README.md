# Bois des Touyas

Site vitrine de l'association **Bois des Touyas**, à Pau (Béarn) : préserver un
bois local d'environ un hectare (10 rue des Touyas, 64000 Pau), partager
gratuitement le bois issu de son entretien et sensibiliser à la nature.

Le bois issu de l'entretien est mis à disposition gratuitement, sans
contrepartie, sur rendez-vous. Les dons sont libres et indépendants de toute
remise de bois : un don n'est ni une condition ni un prix du bois, et la mise
à disposition est ouverte à tous, sans adhésion.

**Site en ligne :** https://fff3347.github.io/BoisDesTouyas/

Site 100 % statique (HTML + CSS, aucun framework, aucun cookie ni traceur,
aucune requête tierce, polices système). Version simple esprit flyer depuis
le 01/01/2027. L'ancienne base de travail Wix a été dépubliée le 01/01/2027.
Ce dépôt est la référence. Hébergement GitHub Pages confirmé, NAS exposé écarté.

## Structure du dépôt

```
index.html      Page d'accueil (contenu principal)
legal.html      Mentions légales & confidentialité (noindex)
style.css       Feuille de style, fond crème et vert foncé
sitemap.xml     Plan du site pour les moteurs de recherche
robots.txt      Règles d'exploration, legal.html exclue
assets/         logo.jpg, favicon.jpg, og-image.jpg
assets/photos/  visuels d'ambiance
assets/         statuts-association-bois-des-touyas.pdf, flyer-bois-des-touyas.pdf
```

## Liens importants (à maintenir à jour)

- Adhésion HelloAsso (30 €/an) : https://www.helloasso.com/associations/bois-des-touyas/adhesions/adhesion-un-an
- Don libre HelloAsso : https://www.helloasso.com/associations/bois-des-touyas/formulaires/1
- Page publique HelloAsso : https://www.helloasso.com/associations/bois-des-touyas

## Développement local

```bash
git clone https://github.com/FFF3347/BoisDesTouyas.git
cd BoisDesTouyas
python3 -m http.server 8000   # puis ouvrir http://localhost:8000
```

## Déploiement (GitHub Pages)

GitHub Pages sert la branche **main**, dossier racine, pas la branche par
défaut. Toute fusion sur main déploie le site en quelques minutes.
Propriété Search Console validée par balise HTML le 01/01/2027 : ne pas
retirer la balise google-site-verification de index.html.

Pour modifier le site : travailler sur une branche, faire valider la preview
commit-pinnée, puis fusionner vers main. Ne pas pousser directement sur main
sans validation.

## Ateliers

Quatre saisons, un dimanche par saison, 11 h / 15 h, enfants bienvenus,
pique-nique familial, escape game et exploration. Dates à annoncer : le site
et HelloAsso disent « en préparation » tant qu'elles ne sont pas fixées.
Pas de WC, pas d'eau potable sur place.

## Points de vigilance

- **Ne jamais committer** de données sensibles (IBAN/RIB, budget, dossiers
  administratifs avec données personnelles)
- **Formulation du don** (décision du 01/01/2027) : le bois est gratuit et
  sans contrepartie, les dons sont libres et indépendants de toute remise de
  bois. Ne jamais présenter le bois comme remis moyennant un don, y compris
  dans les meta descriptions, le JSON-LD et les flyers.
- **Rescrit mécénat** (dossier DGFIP n° 33890137) : déposé le 16/09/2026,
  compléments demandés le 09/12/2026, réponse de l'association déposée le
  18/12/2026, dossier en instruction. L'échéance du délai de six mois se
  situe environ le **18/06/2027**. Si le rescrit est accordé, les dons
  pourront ouvrir droit à un reçu fiscal ; en attendant, aucun reçu n'est
  délivré, et le site ne doit pas promettre de déduction. À la réponse,
  mettre à jour la section soutien et la FAQ de `index.html`.
- Annoncer les dates d'ateliers dès confirmation
- Identité légale : RNA W643014358 · SIREN 109625004 · SIRET 10962500400014 ·
  responsable de la publication : Frédéric Lalanne, Trésorier ·
  contact : boisdestouyas@outlook.com

## Historique

- 01/01/2027 : mix des deux versions du site, puis version simple esprit
  flyer validée et publiée. Flyer 2027 reformulé publié. Page HelloAsso
  alignée. Base Wix dépubliée. Sitemap, robots et Search Console.
  Ateliers « en préparation », chronologie publique allégée.
