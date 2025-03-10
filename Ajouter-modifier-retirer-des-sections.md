Chaque section du CV est décrit en [yaml](https://fr.wikipedia.org/wiki/YAML) dans le fichier  [_data/navigation.yml](../tree/main/_data/navigation.yml) en suivant cette syntaxe : 
```yaml
- name: Mon parcours
  link: /parcours/
```
L'information _name_ correspond ainsi au nom de la catégorie, tandis que _link_ au lien vers la catégorie. Le caractère _#_ permet de mettre en commentaire une section et donc de la masquer temporairement.

Pour ajouter une nouvelle section, suivez les étapes suivantes : 
1. [Modifiez ce fichier](Modifier-un-fichier) pour introduire un nouvel élément dans cette liste, par exemple : 
```yaml
- name: Ma nouvelle page
  link: /nouvelle_page/
```

2. * [Créez le fichier](Créer-un-fichier) correspondant au nom du lien, par exemple ici _nouvelle_page.md_.
