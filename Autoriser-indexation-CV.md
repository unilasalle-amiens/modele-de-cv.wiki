* Par défaut, l'ensemble des pages de votre CV contient l'information suivante qui [interdit l'indexation de votre CV par les moteurs de recherche](https://developers.google.com/search/docs/crawling-indexing/block-indexing?hl=fr) : 
```HTML
<meta name="robots" content="noindex">
```

* Vous pouvez retirer ce bloquage en supprimant l'information suivante de l'entête de vos markdowns :
```
robots: noindex
````