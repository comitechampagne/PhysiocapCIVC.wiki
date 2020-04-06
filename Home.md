# plugin PhysiocapCIVC 

Il s'agit du plugin Physiocap créé par @jhemmi(https://github.com/jhemmi/QgisPhysiocapPlugin), avec des nouvelles fonctionnalités adaptées aux besoins du Comité  Champagne CIVC:
 * un formulaire pour saisir les informations agronomiques de la parcelle à analyser
 * génération d'un fichier csv avec toutes les informations agronomiques, des moyennes de biom/diam/nbsarm
 * génération des cartes interpolées de la parcelle sous forme d'image png. la carte est classifiée en prenant en compte les valeurs moyenne de plusieurs années en Champagne  

Le plugin permet de faire l'ensemble des traitements en 3 étapes:
 *  filtration des données: en utilisant un fichier contour déjà existant, ou en saisissant les informations agronomiques en utilisant le formulaire ajouté, le fichier contour dans ce cas sera généré automatiquement (cas d'une seule parcelle)
 *  calcul des moyennes inter-parcellaires  : permet la génération du fichier csv des moyennes inter-parcellaires
 *  interpolation intra-parcellaire : permet la génération des cartes intra-parcellaires 
## filtration des données 
Pour l'utilisation du plugin, il faut avoir un fichier shp contour (délimitation des parcelles), 2 cas de figures possibles : 
 A-  le fichier contour est disponible
il faut vérifier si le fichier est sous la bonne forme/structure; si oui le fichier est prêt à l'utilisation, sinon la modification de la forme/structure est nécessaire (format : shp, structure : similaire à celle du fichier vierge)
 B- le fichier contour n'est pas disponible
  * s'il s'agit d'une seule parcelle : il faut remplir les informations agronomique en utilisant le formulaire dédié, le contour sera généré automatiquement (il faut cocher la case 'générer le contour à partir des acquisition physiocap)
  * s'il s'agit de plusieurs parcelles : il faut dessiner les parcelles une après l'autre en utilisant le fichier vierge, après la numérisation de chaque parcelle, un formulaire QGIS apparaît pour permettre la saisie des informations agronomiques 
## calcul des moyennes inter-parcellaires
cette étape consiste à générer un fichier csv contenant :
* les informations agronomiques
* les moyennes de BIOM/DIAM/NBSARM 
* le WKT de la/les parcelle(s)
ce fichier peut être converti en shp et réutilisé chaque année
## interpolation intra-parcellaire : 
cette étape permet de générer des cartes intra-parcellaire sous forme d'images; les fichiers png sont disponibles dans un dossier nommé 'cartes'. il faut bien choisir le rayon de l'interpolation selon le mode d'acquisition (tous les rangs/ 1rang/2, ...)