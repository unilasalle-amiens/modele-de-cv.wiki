1. [Ajoutez votre photo](ajoutez-un-fichier) dans le répertoire [assets/imgs](../tree/main/assets/imgs).
2. [Modifiez les sections](Modifier-un-fichier) suivantes du fichier [index.md](../tree/main/index.md) :

<img width="1712" alt="Capture d’écran 2025-03-10 à 12 05 59" src="https://github.com/user-attachments/assets/fe97f459-068c-465a-b4cd-77c87f57a552" />



* _hero_image_ratio_ :nom et chemin du fichier de profil.
* _hero_image_alt_: Texte alternatif pour l'accessibilité
* _hero_image_ratio_ : le ratio d'image parmi les [valeurs suivantes](https://bulma.io/documentation/elements/image/#responsive-images-with-ratios). Vous pouvez passer par un service en ligne tel que [iloveimg.com](https://www.iloveimg.com/crop-image) pour définir la bonne taille pour vos images. 

Vous pouvez appliquer un style particulier à votre image en [modifiant](Modifier-un-fichier) la classe _hero_image_ du fichier [css](https://developer.mozilla.org/fr/docs/Web/CSS) [assets/css/app.scss](../tree/main/assets/css/app.scss). 

Par exemple, pour appliquer un cercle autour de votre photo, vous pouvez ajouter ces informations :

```CSS
.hero_image{
    border-radius: 100%;
    border: solid white 20px;
}
```
Vous trouverez d'autres exemples de style à appliquer [ici](https://www.w3schools.com/css/css3_images.asp).