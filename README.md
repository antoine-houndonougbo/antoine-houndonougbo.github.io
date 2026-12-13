# Portfolio · Antoine HOUNDONOUGBO

Site portfolio bilingue (FR/EN) déployé sur GitHub Pages :
https://antoine-houndonougbo.github.io/

## Structure du dépôt
- `index.html` : Accueil, résumé du profil et indicateurs clés
- `a-propos.html`, `competences.html`, `experience.html` : Parcours, compétences techniques et expériences professionnelles
- `realisations.html` : Résultats d'analyses, figures STROBE et coffre des projets à accès par code (AES-GCM)
- `statistiques.html`, `galerie.html` : Démarche biostatistique et galerie de 31 visualisations R/ggplot2 et QGIS
- `en-action.html` : Photographies de laboratoire, de terrain et de formation (avec emplacement disponible `assets/photos/evenements-01.jpg`)
- `publications.html`, `certifications.html`, `contact.html` : 6 publications à comité de lecture, 3 manuscrits en soumission, 8 badges IBM/Credly et coordonnées
- `cv/` : CV téléchargeables en français (`CV_Antoine_HOUNDONOUGBO_FR.pdf`) et en anglais (`CV_Antoine_HOUNDONOUGBO_EN.pdf`)

## Ajout d'une photo dans l'emplacement libre
1. Nommer le fichier `evenements-01.jpg` et le déposer dans `assets/photos/`.
2. Déposer la version optimisée dans `assets/photos/opt/` (`evenements-01.webp` et `evenements-01.jpg`, largeur 560 px).
3. Remplacer le bloc `<figure class="photo-slot" id="customPhotoSlot">` de `en-action.html` par :
   `<figure class="photo" data-full="assets/photos/evenements-01.jpg"><picture><source srcset="assets/photos/opt/evenements-01.webp" type="image/webp"><img src="assets/photos/opt/evenements-01.jpg" alt="Description de la photo" width="560" height="747" loading="lazy" decoding="async"></picture><figcaption><span lang="fr">Légende</span><span lang="en">Caption</span></figcaption></figure>`
4. Committer et pousser : la photo entre alors dans la visionneuse comme les autres.

## Structure technique
- `sitemap.xml`, `robots.txt` : référencement.
- `.nojekyll` : empêche GitHub Pages d'ignorer certains fichiers.
- Images : `<picture>` avec WebP prioritaire et repli JPEG ou PNG.
- Navigation mobile : bouton menu sous 820 px, navigation complète au-delà.
