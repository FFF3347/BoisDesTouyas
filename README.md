# Bois des Touyas

Site vitrine de l'association **Bois des Touyas**, à Pau (Béarn) : préserver un
bois local d'environ un hectare (10 rue des Touyas, 64000 Pau), partager le
bois issu de son entretien en échange de dons et sensibiliser à la nature.

**Site en ligne :** https://fff3347.github.io/BoisDesTouyas/

Site 100 % statique (HTML + CSS, aucun framework, aucun cookie ni traceur),
migré depuis l'hébergement Wix (conservé tel quel en backup).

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

Pour modifier le site : éditer `index.html` / `style.css`, commit, push — le
déploiement est automatique.

## Points de vigilance

- **Ne jamais committer** de données sensibles (IBAN/RIB, budget, dossiers
  administratifs avec données personnelles)
- Mettre à jour en même temps le **Wix** (backup) ou le rediriger vers ce site
- **Rescrit mécénat** (dossier DGFIP n° 33890137, déposé le 16/09/2026,
  compléments demandés le 09/12/2026 et retournés le 08/12/2026) :
  nouveau délai de 6 mois → réponse attendue d'ici le **09/06/2027**
  (silence = acceptation tacite) — puis remplacer la mention « en cours »
  par « dons déductibles à 66 % » dans `index.html` (section soutien + FAQ)
- Annoncer les dates d'ateliers dans la section « Quatre saisons » dès
  confirmation
- Identité légale : RNA W643014358 · SIREN 109625004 · SIRET 10962500400014 ·
  responsable de la publication : Frédéric Lalanne, Trésorier ·
  contact : boisdestouyas@outlook.com

## Hébergement alternatif (Synology)

Prévu à terme : Web Station sur NAS Synology, un hôte virtuel par dossier
sous `/volume1/web/`, certificat Let's Encrypt, reverse proxy (port 443
uniquement), et tâche planifiée `git pull` pour la synchro auto.
