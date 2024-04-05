Une série de liens, outils et informations autour des fichiers météo pour une utilisation dans les modélisations thermiques, énergétiques ou de confort du bâtiment ou des espaces urbains (EPW)

Wiki commencé sur la base d'un copier-coller de la page [EN] de Matthew Dahlhausen [original](https://github.com/mdahlhausen/epwvis/wiki/Weather-Data-Wiki/)

Pourquoi nous nous intéressons à la météo
-------------------------

- Conception adaptée et sélection des systèmes de chauffage, de ventilation et de climatisation
- Dimensionnement des équipements de chauffage, de ventilation et de climatisation
- Le confort, à l'intérieur comme à l'extérieur
- Prise en compte du changement climatique et des conditions météorologiques futures
- Prise en compte des environnements urbains
- Conception pour la résilience

Types de fichiers météorologiques
----------------------

- Design Days (.ddy) Jours de conception météorologique utilisés pour le dimensionnement des équipements de CVC.
- TMY, TMY2, TMY3 (.epw) Fichiers météorologiques de l'année météorologique type. TMY3 est le plus courant et représente une moyenne de 30 ans de conditions météorologiques pour un lieu donné. Utilisé pour les simulations énergétiques en vue d'améliorer l'efficacité énergétique.
- TMY3, TMY5, TMY7, TMY10 (.epw) Fichiers météorologiques de l'année météorologique typique, mais des 3, 5, 7 ou 10 dernières années. Le "3" dans TMY3 a une signification différente dans ce cas. Utile pour la conception à court terme et les estimations d'efficacité énergétique localisées.
- XMY (.epw) Fichiers météorologiques de l'année météorologique extrême, similaires à TMY mais prenant en compte les conditions météorologiques extrêmes au lieu des conditions météorologiques moyennes ou représentatives. Utile pour les simulations de résilience et pour garantir un fonctionnement sans consommation d'énergie, même lors d'années extrêmes.
- AMY (.epw) Fichiers météorologiques de l'année météorologique annuelle. Les conditions météorologiques d'une année spécifique, utilisées pour calibrer un modèle énergétique.

Design Day Météo
------------------

-   [ASHRAE Climatic Design Conditions 2009/2013/2017](http://ashrae-meteo.info/)
-   ASHRAE 2017 Définitions des conditions de conception au format E+ : [Annuel](http://energyplus.helpserve.com/Knowledgebase/Article/View/145), [Mensuel](http://energyplus.helpserve.com/Knowledgebase/Article/View/146)
-   ASHRAE 2013 Définitions des conditions de conception au format E+ : [Annuel](http://energyplus.helpserve.com/knowledgebase/article/View/129/47/design-conditions-definitions-annual-for-all-ashrae-2013-design-condition-locations), [Mensuel](http://energyplus.helpserve.com/knowledgebase/article/View/130/47/design-conditions-definitions-monthly-all-regions-for-all-ashrae-2013-design-condition-locations)
- Les fichiers .ddy des données de conception ASHRAE 2009 sont distribués avec les données TMY3 pour ce lieu, si elles sont disponibles.

Fiches météo du futur
--------------------

Le changement climatique évolue suffisamment vite pour que les ensembles de données TMY3 ne soient plus valables pour la modélisation des charges ou de l'énergie dans plusieurs décennies. Le temps futur est prédit en utilisant un modèle de circulation globale (GCM) à fine résolution et en simulant le temps futur.

Il existe deux façons de générer des fichiers de prévisions météorologiques. Les approches *Morphing* utilisent un fichier météorologique existant et décalent chaque température horaire d'une valeur fixe, puis ajustent l'humidité en conséquence. Les approches *probabilistes* utilisent un simulateur météorologique pour générer un ensemble de fichiers météorologiques futurs et choisissent ensuite des fichiers représentatifs de l'ensemble. Les approches probabilistes permettent de comprendre comment le changement climatique influence la durée et la gravité des vagues de chaleur, des sécheresses, des vagues de froid et d'autres phénomènes météorologiques ; il s'agit de l'approche privilégiée.

- ($, gratuit si vous fournissez des données) [Indra](https://github.com/paragrastogi/SyntheticWeather) Créez des séries temporelles météorologiques synthétiques à partir d'un enregistrement météorologique court d'au moins un an.

- ($) [WeatherShift](http://www.weather-shift.com/) Génère des fichiers météorologiques futurs pour 250 villes en 2020, 2050 et 2080. Il crée ces fichiers à partir du fichier TMY3 en appliquant un facteur d'échelle dérivé de 14 modèles GCM exécutant le scénario RCP 8.5 du GIEC.

- (Gratuit) [CCWorldWeatherGen](http://www.energy.soton.ac.uk/ccworldweathergen/) Le générateur de fichiers météorologiques mondiaux sur les changements climatiques (CCWorldWeatherGen) vous permet de générer des fichiers météorologiques sur les changements climatiques pour des sites du monde entier, prêts à être utilisés dans des programmes de simulation des performances des bâtiments.

- (Gratuit, données uniquement*) [NARCCAP](http://www.narccap.ucar.edu/) Données météorologiques futures pour différents scénarios climatiques. Nécessité de traduire en format .epw.

- Tiré de ASHRAE HOF 2013 :

    - Les résultats, moyennés sur tous les sites, sont les suivants :
        - La température annuelle sèche au thermomètre de 99,6 % a augmenté de 2,74 °F.
        - La température annuelle sèche de 0,4 % a augmenté de 1,42 °F.
        - Le point de rosée annuel a augmenté de 0,99°F
        - Les degrés-jours de chauffage (base 65°F) ont diminué de 427°F-jours.
        - Les degrés-jours de refroidissement (base 50°F) ont augmenté de 245°F-jours.

Climat urbain ajustements météorologiques
---------------------------------

- (Gratuit) [Générateur de météo urbaine](http://urbanmicroclimate.scripts.mit.edu/index.php). Également [disponible sur Github](https://github.com/hansukyang/UWG_Matlab). (nécessite Matlab)

Sources des fichiers météo
--------------------

-   (Gratuit) [epwmap](http://mostapharoudsari.github.io/epwmap/), une version carte mondiale des données météorologiques librement disponibles, y compris les données d'[EnergyPlus Weather Data](https://energyplus.net/weather)
-   (Gratuit) [OneBuilding.org](http://climate.onebuilding.org/)
-   (Gratuit) [Fichiers de l'année météorologique réelle localisée](https://energysystems.mech.utah.edu/laf/)
-   (€) [Weather Analytics](http://www.weatheranalytics.com/wa/) - vend des données AMY, TMY3, TMY5, TMY7, TMY10 and XMY (*doit être acheté par l'intermédiaire d'IES-VE*). Lieu spécifique ; il ne doit pas nécessairement s'agir d'une station météorologique commerciale.
-   (€) [White Box Technologies](http://weather.whiteboxtechnologies.com/)
-   (€) [Weather Source](http://weather-source.com/)
-   (€) [WeatherShift](http://www.weather-shift.com/) Acheter des données météorologiques futures à l'aide d'une approche de morphing
-   (€) La météo de la zone climatique de la Californie est disponible dans les données T24 distribuées avec CBECC-COM..
-   (Gratuit/€) [WeatherUnderground](https://www.wunderground.com/weather/api) dispose de données météorologiques historiques remontant à plusieurs années pour de nombreuses stations. Il existe une API gratuite pour 500 requêtes par jour, avec un maximum de 10 par minute. Vous pouvez créer votre propre script pour récupérer les données, voir : [ce post de stackexchange](http://opendata.stackexchange.com/questions/4242/historical-weather-data) pour un exemple.
-   (Gratuit) [National Solar Radiation Database](https://nsrdb.nrel.gov/) Source de données météorologiques utilisée par la plupart des outils ci-dessus. Vous devrez générer vos propres fichiers météo à partir des données.

Outils d'analyse météorologique
----------------------

- (Gratuit) [epwvis](https://mdahlhausen.github.io/epwvis/) Outil de visualisation et d'analyse des fichiers .epw.
- (Gratuit) [epwvis-compare](http://jess.ensims.com/epw_compare.html) epwvis, mais compare les fichiers météorologiques.
- (Gratuit) [WeatherSpark](https://weatherspark.com/) Merveilleux site de résumés climatiques graphiques et textuels.
- (Gratuit) [ClimaPlus](http://climaplusbeta.com/) Un outil de conception préliminaire avec des graphiques des conditions extérieures et intérieures pour les bâtiments à ventilation naturelle et à mode mixte.
- (Gratuit) [Ladybug](http://www.grasshopper3d.com/group/ladybug) Ladybug est un plugin environnemental gratuit et open source pour Grasshopper qui aide les concepteurs à créer une architecture respectueuse de l'environnement. La première étape est l'analyse des données météorologiques.
- (Gratuit) [Dragonfly](https://github.com/chriswmackey/Dragonfly) Déformation de fichiers climatiques basés sur des données satellitaires, des paramètres de morphologie urbaine ou des scénarios de changements climatiques futurs.
- (Gratuit) [DView](https://beopt.nrel.gov/downloadDView) Un outil qui permet de visualiser et d'exécuter des statistiques de base sur les fichiers météorologiques. Développé par le NREL dans le cadre de la bibliothèque BeOpt.
- (Gratuit) [ClimateConsultant](http://www.energy-design-tools.aud.ucla.edu/climate-consultant/request-climate-consultant.php) - logiciel autonome permettant de générer de nombreuses options de conception pour les fichiers météorologiques. [Les architectes semblent vraiment apprécier](http://www.aiatopten.org/) la superposition des stratégies de conception sur la carte psychrométrique.
- (Gratuit) [Elements](http://bigladdersoftware.com/projects/elements/) Elements est un logiciel libre, gratuit et multiplateforme permettant de créer et d'éditer des fichiers météorologiques personnalisés pour la modélisation énergétique des bâtiments.
- (Gratuit) [klimmat](http://epw.klimaat.ca/) - rapport pdf basé sur les fichiers météorologiques .epw à travers le monde.
- (Gratuit) [DegreeDays](http://www.degreedays.net/) - outil en ligne pour générer des degrés-jours de chauffage et de refroidissement. Les données mensuelles ne remontent qu'à 36 mois. Si vous voulez remonter plus loin, allez à la source :
- (Gratuit) [Weather Underground](https://www.wunderground.com/) - Malgré son nom, ce site contient de nombreuses données météorologiques de surface pour de nombreux sites hyperlocaux, depuis aussi longtemps qu'une station existe. Bonnes visualisations également.
- (Gratuit) [LMNts architects](https://web.archive.org/web/20151114233208/http://lmnarchitects.com/tech-studio/wp-content/uploads/sites/4/2014/04/Climate/epw-6hour.html) coordonnées parallèles pour l'analyse des composantes des données météorologiques.
- (Gratuit) [ODS Wind Rose](https://www.ods-engineering.com/tools/weather/) Génère des roses des vents à partir d'un fichier .epw et génère un rapport .pdf téléchargeable.
- ($) [Climate Tool](http://www.climate-tool.com/en/links.html) Beaucoup d'outils intéressants pour l'analyse du climat, similaires à ClimateConsultant, mais avec plus de fonctionnalités. Calcul du potentiel des stratégies de chauffage/refroidissement, y compris : ventilation naturelle, refroidissement nocturne, refroidissement par évaporation, chauffage solaire passif et refroidissement solaire passif.
- ($) IES excel macro

Types d'analyses et de graphiques météorologiques
--------------------------------------

- graphique linéaire
- carte thermique
- carte psychrométrique
- graphique des zones (froides, confortables)
- stéréogramme solaire
- rose des vents
- analyse de Mahoney
- indice universel de confort thermique (UTCI)
- autonomie thermique

Rapports et articles pertinents
-----------------------------

-   ASHRAE Handbook of Fundamentals Chapter 14 Climatic Design Information.
-   [Does it Matter Which Weather Data You Use in Energy Simulations?](http://aceee.org/files/proceedings/1996/data/papers/SS96_Panel4_Paper19.pdf)
-   Drury B. Crawley. 1998. ["Which Weather Data Should You Use for Energy Simulations of Commercial Buildings?"](https://energyplus.net/sites/all/modules/custom/weather/weather_files/whichweatherdatashouldyouuseforenergysimulations.pdf) in ASHRAE Transactions, pp. 498-515, Vol. 104, Pt. 2. Atlanta: ASHRAE.
-   Wilcox, S., and W. Marion. 2008. Users manual for TMY3 data sets. Technical Report NREL/TP-581-43156. National Renewable Energy Laboratory, Golden, CO. Available at <http://www.nrel.gov/docs/fy08osti/43156.pdf>.
-   NREL. 2011. National solar radiation database, 1991-2010 update: User's manual. Technical Report NREL/TP-581-41364. National Renewable Energy Laboratory, Golden, CO. Available at [http:// rredc.nrel.gov/solar/old_data/nsrdb/1991-2010/](http://rredc.nrel.gov/solar/old_data/nsrdb/1991-2010/).

Posts pertinents sur Unmet Hours
--------------------------

-   [12-month load calculation in EnergyPlus](https://unmethours.com/question/16146/12-month-load-calculation-in-energyplus/)
-   [What are the available sources for historical weather data?](https://unmethours.com/question/1/what-are-the-available-sources-for-historical-weather-data/)
-   [What is the best way to create an EPW weather file from real data?](https://unmethours.com/question/8598/what-is-the-best-way-to-create-an-epw-weather-file-from-real-data/)
-   [How to generate a DDY file for OpenStudio/Energyplus](https://unmethours.com/question/1662/how-to-generate-a-ddy-file-for-openstudioenergyplus/)
-   [OpenStudio weather file design days](https://unmethours.com/question/17053/openstudio-weather-file-design-days/)

Ressources de code pertinentes
-----------------------

-   [Description du format de fichier EPW](https://bigladdersoftware.com/epx/docs/8-9/auxiliary-programs/energyplus-weather-file-epw-data-dictionary.html)
-   [pyepw](https://github.com/rbuffat/pyepw) - python script for parsing EPW files
-   [ladybug parser](https://github.com/ladybug-analysis-tools/ladybug/blob/master/ladybug/epw.py) - script that processes epw files in python for Ladybug
-   [empsy](http://klimaat.ca/emspy/) - make your own weather files by simulating the world!
-   [epwvis](https://github.com/mdahlhausen/epwvis) - javascript for parsing EPW files

Conseils pour l'utilisation des données météorologiques
---------------------------

- Il faut toujours le tracer pour s'assurer que les données sont propres. Il existe des problèmes connus avec les fichiers TMY3, par exemple Minneapolis.
- Donnez la priorité aux données les plus récentes, puis à l'emplacement le plus proche.
- Les simulations météorologiques qui contiennent des jours nettement plus extrêmes que les design days peuvent entraîner un sous-dimensionnement de l'équipement et des heures non couvertes.
- Utilisez les conditions de conception annuelles pour le chauffage et le refroidissement à partir des fichiers .ddy et ajoutez également les conditions de conception mensuelles pour le refroidissement. Ceci est important pour les bâtiments dont le pic de refroidissement est déterminé par le gain de chaleur solaire plutôt que par la température du bulbe sec, se produisant pendant les mois de l'intersaison avec un angle solaire plus faible.

Ateliers, cours et ressources supplémentaires
-----------------------------------------------


-   IBPSA USA webinar on [Weather Data for Energy Modeling](https://web.archive.org/web/20180331210429/http://www.formfollowsperformance.com/2016/01/webinar-weather-data-for-energy-modeling/)
-   [Autodesk Climate & Site Analysis Wiki](https://web.archive.org/web/20161119155023/http://sustainabilityworkshop.autodesk.com/buildings/climate-site-analysis) demonstrates a climate analysis. Autodesk Ecotect product is discontinued, so repeating this analysis will require another tool.
-   Diego Ibarra's [Climate Analysis Workshop slides](https://web.archive.org/web/20140511195223/http://www.gsd.harvard.edu/research/gsdsquare/Publications/ClimateAnalysisWorkshop.pdf)

Contributors
------------

-   Guillaume Meunier

[les créateurs d'origine](https://github.com/mdahlhausen/epwvis/wiki/Weather-Data-Wiki#contributors)

-   Matthew Dahlhausen
-   Stefan Gracik
-   Ken Takahashi
-   Neil Bulger
-   Parag Rastogi