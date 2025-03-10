# Modification du parcours 

1. [Ajoutez votre CV](ajoutez-un-fichier) dans le répertoire [assets/docs](../tree/main/assets/docs).
2. [Modifiez votre parcours](Modifier-un-fichier) du fichier [parcours.md](../tree/main/parcours.md) et pointez vers votre nouveau CV dans l'entête _download_cv_.

# Modification de la barre latérale : 

Vous pouvez modifier les information de la barre latérale _Mon Parcours_ au moyen du fichier [yaml](https://fr.wikipedia.org/wiki/YAML) dans le fichier  [_data/menu_bar.yml](../tree/main/_data/menu_bar.yml) :

![Capture d’écran 2025-03-10 à 18 25 37](https://github.com/user-attachments/assets/40e4ba89-ea46-414f-84d0-0e93c9c718e7)

Ce fichier contient la syntaxe suivante : 
```yaml
- label: Mon parcours
  items:
    - name: Formation
      link: /parcours#formation
    - name: Expériences
      link: /parcours#expériences
    - name: Compétences
      link: /parcours#compétences
    - name: Centres d’intérêt
      link: /parcours#centres-dintérêt
```

où les éléments : 
* _name_ : correspond au nom affiché dans la bar 
* _link_ : correspond au renvoie l'information de la page sous la forme /parcours#titre


