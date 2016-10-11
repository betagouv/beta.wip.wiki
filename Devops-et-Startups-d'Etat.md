L'Incubateur de Services Numériques a pour vocation la création de Startups d'État, des équipes restreintes capables d'identifier en un temps court (6 mois environ) une solution à un « irritant » caractérisant la relation entre l'administration et certains de ses usagers, rendue possible par les outils, les pratiques et la culture de l'Internet : une solution « numérique ».

Nous poursuivons secondairement les objectifs suivants, qui induisent certaines « bonnes pratiques » de développement.

## Faciliter la contribution

Le code source des produits développés par l'Incubateur est en général libre. Librement accessible sur GitHub (ou une plateforme équivalente) et publié sous une licence libre.

L'Incubateur laisse aux équipes techniques le libre choix des technologies employées, avec une préférence pour les souches libres qui ne constitue pas une obligation.

Il devrait possible pour un contributeur n'appartenant pas à l'Incubateur d'obtenir le code source d'un de ces produits, de réaliser une modification, et de la reverser au produit. Sur GitHub par exemple, le mécanisme des reversements est celui des Pull Requests.

### Tests automatisés

Les tests automatisés favorisent la contribution en permettant de vérifier que les modifications apportées n'ont pas introduit une régression. Idéalement, ces tests existent au niveau technique mais également au niveau fonctionnel.

> #### Exemples:
> - [Mes Aides](https://mes-aides.gouv.fr/tests/)
> - [Embauche](https://github.com/sgmap/cout-embauche/tree/gh-pages/test)

### Documentation et outillage d'installation

Une bonne documentation d'installation favorise la contribution en permettant de faire tourner le produit sur la machine du contributeur.

Le plus possible, des procédures d'installation automatisées (scripts…) se substituent à une documentation en prose : cela réduit pour le contributeur le risque d'erreur (et donc de frustration) et l'ambiguité inhérente à la documentation en prose.

La plupart des plateformes de développement « modernes » proposent un outil de gestion des dépendances (_package manager_) qui prend également en charge l'exécution de l'application. Idéalement, une documentation « exécutable » d'installation se réduira donc à quelque chose comme:

```
git clone <adresse du dépot>
<package manager> install
<package manager> start
# naviguer vers http://localhost/
```

### Docker et outils de virtualisation

Certains produits se composent de plusieurs applications tournant sur des serveurs distincts ; un ou plusieurs composants applicatifs qui peuvent être complétés par un ou plusieurs composants « support » (base de données par exemple).

Les outils de virtualisation, parmi lesquels Docker est actuellement populaire car il propose une virtualisation sous forme de _containers_ très peu gourmands en ressources système, permettent de généraliser la notion de dépendances applicatives et autorisent la description de systèmes distribués complexes.

Du point de vue du contributeur, le résultat est que la documentation d'installation « exécutable » se réduit à quelque chose comme :

```
git clone <adresse du dépot>
docker-compose up
# naviguer vers http://localhost/
```

### Review apps

Pour certains de nos sites compatibles avec Heroku (voir ci-dessous), il n'est même pas nécessaire d'installer localement le code source pour être en mesure de constater de visu l'effet d'une modification : il suffit de créer une Pull Request dans Github et une instance du site intégrant cette modification est créée automatiquement.

> #### Exemples:
> - beta.gouv.fr (voir le [guide de contribution](https://github.com/sgmap/beta.gouv.fr/blob/gh-pages/CONTRIBUTING.md#prévisualisation-staging)).

## Faciliter le déploiement continu

Le développement itératif suppose de minimiser le délai qui s'écoule entre l'idée d'une fonctionnalité supposée avoir de l'intérêt pour les utilisateurs, et la mise en service d'une implémentation de cette idée. Aujourd'hui, ce délai peut être réduit à quelques minutes : dès que du code est écrit pour implémenter une idée, ce code peut être « poussé » jusqu'au serveur de production et on peut constater l'adhésion (ou non) des usagers à cette fonctionnalité.

### 12-factor apps
### intégration continue
### _You build it, you run it_

## Faciliter la reprise ou la réplication du service

Les produits de l'Incubateur ont vocation à être repris par d'autres administrations. Ils doivent alors satisfaire à des contraintes de sécurité, de disponibilité, et de résilience en cas de panne ou d'attaque extérieure.

Certaines pratiques de développement peu coûteuses à déployer pendant les phases de construction des produits vont favoriser ces propriétés. C'est en particulier le cas des pratiques qui ont pour effet de faciliter la contribution et la livraison continue de valeur d'usage, évoquées plus haut. Celles qui suivent visent spécifiquement la reprise ou la réplication.

### Tests de reprise