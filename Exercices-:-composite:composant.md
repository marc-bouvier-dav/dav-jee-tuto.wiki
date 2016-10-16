Exercice 1.
-----------
Dans le projet [005-persistence](https://github.com/marc-bouvier-dav/dav-jee-tuto/tree/master/005-persistence), transformer la liste des formations (id="liste-formations") en un composite component indépendant.
Le composant permettant de
- lister les éléments d'une collection de Formation
- Lors de la sélection d'une ligne, mettre à jour une liste de composants
- Positionner la Formation correspondant à une ligne sélectionnée dans une variable

L'interface du composant sera la suivante :

```
    <cc:interface shortDescription="Ce composant permet d'afficher une liste de Formations">
        <cc:attribute name="rowSelectUpdate" type="java.lang.String"
                      shortDescription="Liste des composants à mettre à jour lors de la sélection d'une ligne de la liste de formations"/>
        <cc:attribute name="value" type="java.util.Collection" shortDescription="Collection de Formation sur laquelle le tableau est construit"/>
        <cc:attribute name="selection" type="fr.davidson.sample.jee.domain.model.formation.Formation" shortDescription="Valeur sélectionnée"/>
    </cc:interface>
```

Le composant sera utilisé de la façon suivante : 

```
<dav:formationListe 
   value="#{formationsManagedBean.formations}"
   selection="#{sessionFormationManagedBean.sessionFormation.formation}"
   rowSelectUpdate=":nouvelle-session"/>
```
