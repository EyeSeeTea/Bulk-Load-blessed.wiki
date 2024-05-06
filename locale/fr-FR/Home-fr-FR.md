- [Interface](#interface)
- [Cas d’utilisation](#cas-d-utilisation)
- [Contributions](#Contributions)

Bulk Load est une application DHIS2 pour l’interconnexion des fichiers DHIS2 et Excel. 

## Bulk Load, une solution intéressante

- Excel généré automatiquement : Il n’est pas nécessaire d’effectuer un mapping manuel entre les données DHIS et les colonnes du fichier Excel.
- **Validation** : Les cellules du fichier Excel résultant incluent une validation en fonction du type de données : nombres, jeux d’options, chaînes de caractères, dates, etc.
- Thèmes : Vous pouvez personnaliser la couleur et l’apparence d'Excel résultant, y compris un en-tête personnalisé.
- **Avancé** : Si vous avez besoin de modèles personnalisés, vous pouvez les construire en déployant un effort minimal pour le développement.

## Video Tutoriales

### User Tutorial
<div align="center">
  <a href="https://www.youtube.com/watch?v=iscozfzK6NU"><img width="600" src="https://github.com/EyeSeeTea/Bulk-Load-blessed/assets/108925044/2f09b08c-971b-455c-b480-88b336f8c379" alt="youtube tutorial screenshot"></a>
</div>

### Admin Tutorial
<div align="center">
  <a href="https://www.youtube.com/watch?v=XaalL_zX4H8"><img width="600" src="https://github.com/EyeSeeTea/Bulk-Load-blessed/assets/108925044/3915205f-5072-4b26-80f4-022d7782fb02" alt="youtube tutorial screenshot"></a>
</div>

## Interface

L’interface de Bulk Load offre quatre sections principales :

- **Télécharger le modèle** crée un fichier Excel avec les champs d’un programme/ensemble de données
- **Import** **data** charge les données d’un fichier Excel
- **Thèmes** concevoir un aspect visuel personnalisé pour le fichier Excel
- **Réglages** configure et définit les options disponibles pour les modèles Bulk Load.

![Screenshot]( https://raw.githubusercontent.com/wiki/EyeSeeTea/Bulk-Load-blessed/intro/Untitled.png)

## Cas d’utilisation

Il existe un certain nombre de situations où vous pourriez avoir besoin d’utiliser Bulk Load :

- Les personnes chargées d’enregistrer les événements ou de saisir des informations pour les ensembles de données ne connaissent pas DHIS2, mais qui sont familiarisées avec les feuilles de calcul Excel.
- Il n’y a pas de moyen facile d’accéder à l’instance DHIS2, par exemple par manque d’infrastructure ou de connectivité. Dans ce cas, les tableurs offrent une solution standard presque aussi efficace que la saisie directe des données dans le DHIS2.
- Vous voulez un seul formulaire pour entrer les données de plusieurs OU à la fois.
- Vous ne voulez pas donner accès aux données existantes dans l’instance DHIS2 pour des raisons de sécurité ou de confidentialité, mais vous devez saisir les données recueillies par un utilisateur.

# Contributions

Comme tout autre logiciel de EyeSeeTea, il est à source ouverte (licence publique générale GNU v3.0). Utilisez-le autant que vous voulez à votre propre responsabilité.

Le code-source est [disponible sur GitHub. ](https://github.com/EyeSeeTea/Bulk-Load-blessed) Nous sommes réceptifs à toute contribution, donc si vous en avez, n’hésitez pas à nous envoyer votre code. 

