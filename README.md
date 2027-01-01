# Bois des Touyas

Site vitrine de l'association **Bois des Touyas**, à Pau (Béarn) : préserver un
bois local d'environ un hectare (10 rue des Touyas, 64000 Pau), partager
gratuitement le bois issu de son entretien et sensibiliser à la nature.

Le bois issu de l'entretien est mis à disposition gratuitement, sans
contrepartie, sur rendez-vous. Les dons sont libres et indépendants de toute
remise de bois : un don n'est ni une condition ni un prix du bois, et la mise
à disposition est ouverte à tous, sans adhésion.

**Site en ligne :** https://fff3347.github.io/BoisDesTouyas/

Site 100 % statique (HTML + CSS, aucun framework, aucun cookie ni traceur).
La version Wix n'est pas le site officiel : c'est une base de travail
conservée en backup. Ce dépôt est la référence.

## Structure du dépôt

```
index.html      Page d'accueil (contenu principal)
legal.html      Mentions légales & confidentialité (noindex)
style.css       Feuille de style — thème « Garden » (palette OKLCH, conforme WCAG AA)
assets/         logo.jpg, favicon.jpg, og-image.jpg (hero + partage)
assets/photos/  3 photos du bois (galerie)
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

Le site est servi par GitHub Pages (HTTPS forcé) depuis la branche par défaut
`vibe/bois-des-touyas-wix-79f80b` (miroir de `main`) : **Settings → Pages**.
Toute poussée sur cette branche déploie automatiquement le site en 1-2 min.

Pour modifier le site : travailler sur une branche, faire valider la preview,
puis fusionner. Ne pas pousser directement sur la branche déployée sans
validation.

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
- Annoncer les dates d'ateliers dans la section « Quatre saisons » dès
  confirmation
- Identité légale : RNA W643014358 · SIREN 109625004 · SIRET 10962500400014 ·
  responsable de la publication : Frédéric Lalanne, Trésorier ·
  contact : boisdestouyas@outlook.com

## Hébergement alternatif (Synology)

Prévu à terme : Web Station sur NAS Synology, un hôte virtuel par dossier
sous `/volume1/web/`, certificat Let's Encrypt, reverse proxy (port 443
uniquement), et tâche planifiée `git pull` pour la synchro auto.

## Historique

- Janvier 2027 : version mix — fusion de la version du dépôt et de la
  version index.html versée par Fred (section « Récupérer du bois »,
  chronologie, bureau), formulation du don alignée, rescrit corrigé.
