# Healthy Food — Site finalisé (v2)

Nouvelle version du site, reconstruite pour convertir les visiteurs en clients.
Elle remplace l'ancien `index.html` — tout le reste (images, pages légales) est repris tel quel.

## Ce qui a changé (et pourquoi ça attire plus de clients)

1. **Hero qui vend** : promesse claire (« Cuisiner sain, sans se priver, sans y passer des heures »),
   double appel à l'action (Pack −20 % / ebooks dès 7,90 €) et preuves de confiance immédiates.
2. **Le Pack mis en avant partout** : carte mise en évidence, tableau comparatif
   (3 ebooks à l'unité = 23,70 € → Pack 15,92 €, économie de 7,78 € + bonus offert).
3. **Aperçu des recettes filtrable** (Toutes / Vegan / Healthy) avec les calories — le visiteur
   goûte avant d'acheter.
4. **Aimant gratuit visible** : le menu de Noël complet (3 recettes détaillées + liste de courses)
   n'est plus caché derrière un bouton — il donne envie d'acheter les 45 recettes.
5. **Outils gratuits qui font revenir** : calendrier de saison (12 mois), liste de courses
   interactive mémorisée, défi 7 jours avec progression, batch cooking, tableau de conservation,
   substitutions. Tout est conservé de l'ancienne version, mieux présenté.
6. **Confiance** : avis Google (lien + QR code), FAQ en accordéon, contact, paiement sécurisé rappelé
   à chaque étape, mentions légales / CGV / confidentialité inchangées.
7. **Menu déroulant « Tout le site »** : dans la barre de navigation, un menu liste toutes les
   rubriques — boutique, Pack, menu de Noël gratuit, recettes, outils, saison, FAQ, avis Google,
   contact — pour que le visiteur trouve tout en un clic (sur mobile, le menu ☰ fait la même chose).
8. **Technique** : plus de Tailwind en CDN ni de musique automatique — CSS/JS légers intégrés,
   site rapide, responsive (mobile + barre d'achat fixe), accessible, SEO renforcé
   (titre, description, Open Graph, données structurées Produits + Recette + FAQ).

## Ce qui n'a PAS changé

- Les prix : 7,90 € par ebook, Pack 15,92 € au lieu de 23,70 € (prix normal après l'offre : 19,90 €), Dressage 5,00 €.
- Les liens d'achat Payhip (2RVia, HqhO7, kLK5z, 61luL, ER5MQ).
- L'e-mail de contact : yvotchotcho@yahoo.fr.
- Le lien d'avis Google et le QR code : ils pointent désormais vers la fiche Google Maps « Healthy Food / Manger Sain » (https://maps.app.goo.gl/tChBFgR6DzTD5teH8), qui remplace l'ancien lien g.page mort. Si Yves récupère plus tard le lien direct du formulaire d'avis (« Obtenir des avis » dans le gestionnaire Google), il suffira de le remettre à la place.
- Toutes les recettes, les calories et les contenus des outils (saison, liste, défi, menu Noël).

## Mise en ligne (GitHub Pages)

1. Sur GitHub, ouvrez le dépôt `yallouche90-beep/healthy-food`.
2. Remplacez **tous les fichiers** par ceux de ce dossier (ou téléversez le ZIP décompressé).
   Les noms de fichiers sont identiques à l'ancienne version : aucune autre modification n'est nécessaire.
3. Attendez 1 à 2 minutes, puis vérifiez https://yallouche90-beep.github.io/healthy-food/
   (pensez à actualiser avec Ctrl+F5 / Cmd+Maj+R si l'ancienne page reste affichée).
4. Testez un bouton d'achat Payhip et le menu mobile sur téléphone.

## Le formulaire e-mail du menu gratuit (nouveau)

La section « Menu de Noël » contient désormais un formulaire « Recevez le
menu gratuit par e-mail ». Il fonctionne sans compte et sans frais, via le
service FormSubmit (formsubmit.co) :
- le visiteur laisse son e-mail (avec une case de consentement obligatoire) ;
- vous recevez son e-mail à yvotchotcho@yahoo.fr ;
- vous lui envoyez le menu en répondant à cet e-mail (voir le texte à
  copier ci-dessous).

**Pourquoi pas d'envoi automatique ?** La page anti-spam de FormSubmit
était beaucoup trop lente sur mobile (page blanche qui tourne sans fin),
donc le captcha a été désactivé : le formulaire part instantanément.
En contrepartie, la réponse automatique est désactivée elle aussi — c'est
vous qui envoyez le menu à chaque nouvel inscrit, en un copier-coller.
À ce volume, c'est rapide, et c'est même plus personnel.

**Texte de réponse à copier-coller pour chaque nouvel inscrit :**
> Bonjour et merci ! Voici votre Menu de Réveillon Healthy & Vegan offert :
> https://yallouche90-beep.github.io/healthy-food/#menu-noel
> Velouté de châtaignes (220 kcal), Courge butternut farcie (440 kcal),
> Bûche chocolat & poire (260 kcal), soit environ 920 kcal par personne.
> La liste de courses est sur la même page. Bonnes fêtes et bonne
> cuisine ! — Healthy Food Manger Sain
>
> Et le menu du mois de janvier est là :
> https://yallouche90-beep.github.io/healthy-food/#menu-du-mois

## Mesurer l'audience gratuitement (GoatCounter)

Le site compte désormais ses visites avec GoatCounter, un outil gratuit
et respectueux de la vie privée (pas de cookies, pas de bandeau à
ajouter). Le code est déjà dans la page, mais il ne comptera rien tant
que le compte n'est pas créé :

1. Allez sur https://goatcounter.com et créez le compte gratuit.
2. Choisissez comme code de site : `healthyfood` (c'est celui qui est
   déjà écrit dans la page).
3. Une fois le compte créé, les visites apparaissent sur
   https://healthyfood.goatcounter.com — visiteurs, pages vues, et
   d'où viennent les gens.
4. Si vous choisissez un autre code de site, dites-le à Muse : il
   mettra à jour l'adresse dans la page.

**Étape indispensable après la mise en ligne : l'activation.**
1. Mettez les fichiers en ligne comme d'habitude.
2. Sur le site en ligne, remplissez vous-même le formulaire avec votre
   propre e-mail et envoyez-le.
3. Ouvrez votre boîte yvotchotcho@yahoo.fr : FormSubmit vous a envoyé un
   e-mail de confirmation — cliquez sur le lien d'activation.
4. Tant que ce lien n'est pas cliqué, les inscriptions sont mises en
   attente et vous ne recevez rien. Vérifiez aussi vos spams si l'e-mail
   de confirmation n'arrive pas.
5. Refaites un test avec une autre adresse e-mail : vous devez recevoir
   l'inscription dans votre boîte.

La politique de confidentialité a été mise à jour en conséquence
(collecte de l'e-mail, finalité, désinscription, FormSubmit).

## Fichiers

- `index.html` — le nouveau site complet (CSS + JS intégrés, aucune dépendance externe).
- `cgv.html`, `mentions-legales.html`, `politique-confidentialite.html` — inchangés.
- `robots.txt`, `sitemap.xml` — sitemap mis à jour (08/12/2026).
- Images `.webp` / `.png` / `.jpg` — reprises de l'ancienne version.
- `LISEZ-MOI.md` — ce fichier (ne pas mettre en ligne, ou le laisser : il ne gêne pas le site).
