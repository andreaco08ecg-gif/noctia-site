# NoctIA

Site vitrine statique en français, sans dépendance de compilation. Pour le prévisualiser, lancez `python3 -m http.server 8000` depuis la racine, puis ouvrez `http://localhost:8000/`.

## Préparer la mise en ligne

Complétez la page [Mentions légales](mentions-legales.html) avec les informations vérifiées de l’éditeur et retirez l’encart de brouillon. Renseignez également les modalités de traitement des données de rendez-vous par NoctIA, notamment le contact d’exercice des droits. Limitez les coordonnées publiées à celles qui sont nécessaires. Le [guide de Service Public Entreprendre](https://entreprendre.service-public.gouv.fr/vosdroits/F37351) détaille les mentions selon le statut.

## GitHub Pages et domaine

1. Dans **Settings → Pages**, choisissez **Deploy from a branch**, la branche contenant les fichiers et **/(root)**.
2. Vérifiez la propriété de `noctia-ia.fr` dans les paramètres GitHub du compte, puis enregistrez `noctia-ia.fr` dans **Custom domain** sur le dépôt. Le fichier `CNAME` à la racine contient déjà ce nom.
3. Chez le fournisseur DNS, configurez le domaine racine (`@`) avec les quatre adresses IPv4 GitHub Pages ci-dessous.
4. Une fois la vérification DNS terminée et le certificat disponible, activez **Enforce HTTPS**.

| Type | Hôte | Valeur |
| --- | --- | --- |
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |

[Documentation GitHub Pages sur les domaines personnalisés](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site)
