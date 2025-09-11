Une série de liens, outils et informations autour des fichiers météo pour une utilisation dans les modélisations thermiques, énergétiques ou de confort du bâtiment ou des espaces urbains (EPW)

Wiki commencé sur la base d'un copier-coller de la page [EN] de Matthew Dahlhausen [original](https://github.com/mdahlhausen/epwvis/wiki/Weather-Data-Wiki/)

![](https://github.com/Alliages/meteo/blob/main/Capture%20d'%C3%A9cran%202024-04-05%20062920.png)

Pourquoi nous nous intéressons à la météo
-------------------------

A chaque fois qu’une étude environnementale (confort, conso, ou autre) est faite, elle utilise un « fichier météo » qui permet de plonger l’objet d’étude dans un environnement météorologique. 

Ce fichier dès lors, oriente forcément toutes les hypothèses et surtout les résultats. **Choisir un fichier est sans doute l’hypothèse** qui peut avoir le plus d’impact sur des études. Un fichier qui ne correspond pas au climat actuel pourra faire dire tout autre chose à une étude, surtout maintenant que nous entrons dans l’ère de la performance et souvent même des engagements de performance qui vont avec.

Pour des études au pas horaire (ce qui est bien souvent le cas) il faut avoir 8760 informations (une par heure) qui permettent de lancer les calculs. Par exemple il peut être nécessaire d’avoir 8760 informations de température de l’air ou 8760 informations sur l’ensoleillement, l’humidité….
Les fichiers météo sont donc un simple tableau de 8760 lignes et autant de colonnes que d’informations nécessaires, par exemple, les fichiers de la RE2020 comportent 9 valeurs allant de la température de l’air à la vitesse du vent.

Ces fichiers caractérisent une météo, une « année » donnée à un endroit précis, parfois cette « année » est issue de moyenne sur plusieurs années (10 ans, 30 ans), parfois des données créées de toutes pièces, qui peuvent projeter le futur, parfois c'est un mélange de tout ça. Il faut donc savoir à quel type de données nous avons à faire, il faut décrire ce fichier météo, le caractériser selon différents indicateurs pertinents pour les études. Par exemple dans le cadre de la RE2020, le fichier météo utilisé représente une région entière en étant basé sur une localisation précise. Il y a en réalité 2 fichiers utilisés. Un premier fichier représente une année moyenne sur la base de fichiers annuels des données mesurées par Météo-France sur la période de janvier 2000 à décembre 2018 et il sert pour les consommation. Par contre pour l'inconfort (le DH) le calcul est fait avec le même fichier météo mais avec l’insertion d’une séquence caniculaire.

![](https://github.com/Alliages/meteo/blob/main/Capture%20d'%C3%A9cran%202025-09-11%20132903.png)

Le format un peu standard est **le fichier .epw** qui rassemble 35 informations au pas horaire et qui peut se lire avec un simple éditeur de texte (notepad) ou excel.

En synthèse, on se sert des fichiers météos pour :
- Conception adaptée et sélection des systèmes de chauffage, de ventilation et de climatisation
- Dimensionnement des équipements de chauffage, de ventilation et de climatisation
- Le confort, à l'intérieur comme à l'extérieur
- Prise en compte du changement climatique et des conditions météorologiques futures
- Prise en compte des environnements urbains
- Conception pour la résilience

Il est primordial de comprendre ce qu'il y a dans les fichiers météo utilisés.

Types de fichiers météorologiques
----------------------

- Design Days (.ddy) Jours de conception météorologique utilisés pour le dimensionnement des équipements de CVC (monde Anglo-Saxons).

Les .epw peuvent cacher en réalité **de nombreux formats de fichier météo** (voir tout en bas la description du format) :

- TMY, TMY2, TMY3 (.epw) Fichiers météorologiques de l'année météorologique type. TMY3 est le plus courant et représente une moyenne de 30 ans de conditions météorologiques pour un lieu donné. Utilisé pour les simulations énergétiques en vue d'améliorer l'efficacité énergétique.
- TMY3, TMY5, TMY7, TMY10 (.epw) Fichiers météorologiques de l'année météorologique typique, mais des 3, 5, 7 ou 10 dernières années. Le "3" dans TMY3 a une signification différente dans ce cas. Utile pour la conception à court terme et les estimations d'efficacité énergétique localisées.
- XMY (.epw) Fichiers météorologiques de l'année météorologique extrême, similaires à TMY mais prenant en compte les conditions météorologiques extrêmes au lieu des conditions météorologiques moyennes ou représentatives. Utile pour les simulations de résilience et pour garantir un fonctionnement sans consommation d'énergie, même lors d'années extrêmes.
- AMY (.epw) Fichiers météorologiques de l'année météorologique annuelle. Les conditions météorologiques d'une année spécifique, utilisées pour calibrer un modèle énergétique.
- **N'importe quelle type de fichier météo peut-être enregistré au format .epw**

![](https://github.com/Alliages/meteo/blob/main/Capture%20d'%C3%A9cran%202024-04-05%20084213.png)
_extrait d'un .epw_

Design Day Météo
------------------

-   [ASHRAE Climatic Design Conditions 2009/2013/2017](http://ashrae-meteo.info/)
-   ASHRAE 2017 Définitions des conditions de conception au format EnergyPlus (E+) : [Annuel](https://energyplushelp.freshdesk.com/support/solutions/articles/67000709369-2017-annual-design-conditions-definitions-for-all-ashrae-design-condition-locations), [Mensuel](https://energyplushelp.freshdesk.com/support/solutions/articles/67000709378-2017-monthly-design-conditions-definitions-individual-regions-for-all-ashrae-design-condition-locat)
- Les fichiers .ddy des données de conception ASHRAE 2009 sont distribués avec les données TMY3 pour ce lieu, si elles sont disponibles.

Fichiers météo du futur
--------------------

Le changement climatique évolue suffisamment vite pour que l'ensemble des données météorologiques ne soient plus valables dans plusieurs décennies et que le confort d'aujourd'hui soit très différent du confort futur. Il devient indispensable de passer d'une moyenne ancienne ou actuelle dans les fichiers .epw à **des données futures anticipant les évolutions à venir**.

Il existe deux grandes façons de générer des fichiers de prévisions météorologiques. Les approches *Morphing* utilisent un fichier météorologique existant et décalent chaque température horaire d'une valeur (souvent fixe), puis ajustent l'humidité en conséquence. Les approches *probabilistes* utilisent un simulateur météorologique pour générer un ensemble de fichiers météorologiques futurs et choisissent ensuite des fichiers représentatifs de l'ensemble. Les approches probabilistes permettent de comprendre comment le changement climatique influence la durée et la gravité des vagues de chaleur, des sécheresses, des vagues de froid et d'autres phénomènes météorologiques ; il s'agit de l'approche privilégiée.

Attention, les fichiers météo du futur sont la plupart du temps des fichiers moyen et donc ne prennent pas en compte une canicule à l'échelle de temps choisi. Il est possible d'avoir des températures plus élevées en canicule aujourd'hui qu'une moyenne en 2050 par exemple.

- ($, gratuit si vous fournissez des données) [Indra](https://github.com/paragrastogi/SyntheticWeather) Créez des séries temporelles météorologiques synthétiques à partir d'un enregistrement météorologique court d'au moins un an.
- ($) [WeatherShift](https://weathershift.com/). L'outil WeatherShift™ utilise des données issues de la modélisation du changement climatique mondial pour produire des fichiers météorologiques .epw et des fichiers Design Day ajustés en fonction de l'évolution des conditions climatiques. Les données projetées peuvent être visualisées pour plusieurs périodes futures en fonction du scénario d'émission sélectionné.
- (Gratuit) [CCWorldWeatherGen](http://www.energy.soton.ac.uk/ccworldweathergen/) Le générateur de fichiers météorologiques mondiaux sur les changements climatiques (CCWorldWeatherGen) vous permet de générer des fichiers météorologiques sur les changements climatiques pour des sites du monde entier, prêts à être utilisés dans des programmes de simulation des performances des bâtiments.
- (Gratuit, données uniquement*) [NARCCAP](http://www.narccap.ucar.edu/) Données météorologiques futures pour différents scénarios climatiques uniquement États-Unis, Canada et nord du Mexique. Nécessité de traduire en format .epw.
-  (gratuit) [Climate.Onebuidling](https://climate.onebuilding.org/sources/default.html) a quelques fichiers futurs en téléchargement, Brésil, Canada et Ireland à date (fin 2024)
-  (gratuit) [epwshiftr](https://ideas-lab-nus.github.io/epwshiftr/), script en language R qui permet de créer les futurs fichiers météo EnergyPlus en utilisant les données CMIP6
- ($) [Meteonorm](https://meteonorm.com/en/), un logiciel très complet qui combine des sources de station météo et des modèles de calcul pour interpoler des fichiers météo. Il comprend trois scénarios du GIEC et permet des projections jusqu'en 2100.
- [Utilisation de Meteonorm](https://www.manifeste-batiment-durable.fr/?STD-donnees-climatiques), une méthode pour créer des fichiers météonorm par un [collectif d'ingénieurs dans un manifeste](https://www.manifeste-batiment-durable.fr/)
- (gratuit) [Future Weather Generator](https://future-weather-generator.adai.pt/), est une application Java destinée aux chercheurs et aux professionnels de la conception de bâtiments. L'application transforme les fichiers .epw, en fonction des futurs scénarios de changement climatique.
- (gratuit et payant) [DRIAS](https://www.drias-climat.fr/), permet de fournir des sources de données (pas des .epw) sur la météo futur en France
- (gratuit) [TRACC](https://data.ademe.fr/datasets?q=prospectives&sort=createdAt%3A1&topics=2t1Cs5dpUmklGH5jL4GMe,fJZXrdcRGP), 48 fichiers, pour les 8 zones thermiques, pour 3 évolutions possibles (+2°C, +2,7°C et +4°C par rapport à la période préindustrielle) et avec 2 scénarios de températures, un fichier médian et un fichier incluant un épisode de vague de chaleur parmi les 5 % de vagues de chaleur les plus sévères.
- (gratuit, tuto) [Tuto : évaluer le besoin en climatisation avec un réchauffement de 4°C (ou comment réaliser des projections climatiques “TRACC”)](https://callendar.medium.com/tuto-r%C3%A9aliser-des-projections-climatique-pour-le-sc%C3%A9nario-4-c-du-plan-national-dadaptation-6529ab3d6522) par Callendar
- (gratuit) [Projections du PNACC3](https://pnacc3.climint.com/), Cette application de Callendar permet d'extraire simplement les projections climatiques de référence du prochain Plan National d'Adaptation au Changement Climatique pour n'importe quel lieu en France métropolitaine et de donner des chiffres clés

Vous pouvez aussi, mais c'est **scientifiquement moins fiable**, faire de l'analogie climatique en utilisant une autre ville pour décrire le climat futur de la ville étudiée. Aussi appelé décalage ou migration ou translation climatique c’est le fait de décrire une météo à un endroit donnée (par exemple une vague de chaleur) par une analogie dans un autre endroit. C'est faire une étude avec le nord de l'espagne pour la ville de Paris. Idéalement cette méthode est à éviter en simulation car l'ensemble des paramètres (température, humidité...) d'un endroit ne vont pas bien représenter le futur d'un endroit. L'analogie comme son nom l'indique doit surtout servir à se faire une idée globale et pour parler d'adaptation.
- [Climate Comparer](https://climatecomparer.climint.com/) de Callendar
- [Climate Analogues](https://climate-analogues.climate.copernicus.eu/) de Copernicus
- [Climate feel like](https://fitzlab.shinyapps.io/cityapp/) de [Matt Fitzpatrick](https://www.umces.edu/matt-fitzpatrick)


Climat urbain et ajustements météorologiques
---------------------------------

Comment passer d'un fichier météo, souvent à l'extérieur des villes (aéroport ou aérodrome) à un fichier représentant mieux le coeur des villes avec ses îlots de chaleur urbain (ICU) ?

- (Gratuit) [Urban Weather Generator - UWG](https://urbanmicroclimate.scripts.mit.edu/uwg.php), ancienne version. Également [disponible sur Github](https://github.com/hansukyang/UWG_Matlab) (nécessite Matlab). Mais surtout la dernière version python parfaitement fonctionnelle [UWG Python par Ladybug](https://github.com/ladybug-tools/uwg)
- ($) [Meteonorm intègre l'ICU](https://meteonorm.com/en/changelog#meteonorm-7-3-3) via H2020 climate-fit.city

Sources des fichiers météo
--------------------

Comment fabriquer des fichiers météo ?

-   (Gratuit) [Ladybug epwmap](https://www.ladybug.tools/epwmap/), une version carte mondiale des données météorologiques librement disponibles, y compris les données d'[EnergyPlus Weather Data](https://energyplus.net/weather)
-   (Gratuit) [OneBuilding.org](http://climate.onebuilding.org/), Dépôt de données climatiques gratuites pour la simulation de la performance des bâtiments
-   (€) [MeteoNorm](https://meteonorm.com/en/), LE logiciel de création de fichier météo interpolés qui permet aussi de créer des .epw à partir de données externes
-   [Utilisation de Meteonorm](https://www.manifeste-batiment-durable.fr/?STD-donnees-climatiques), une méthode pour créer des fichiers météonorm par un [collectif d'ingénieurs dans un manifeste](https://www.manifeste-batiment-durable.fr/)
-   (€) [White Box Technologies](http://weather.whiteboxtechnologies.com/), fournit des outils utiles pour trouver des fichiers météorologiques pour les années typiques et les années historiques
-   (Gratuit) [InfoClimat](https://www.infoclimat.fr/opendata/), données brut à télécharger avec une API
-   (Gratuit/€) [Best Free Alternatives to the Wunderground Weather API](https://medium.com/@imdipto/best-free-alternatives-to-the-wunderground-weather-api-21acb22450e6)
-   (Gratuit) [National Solar Radiation Database](https://nsrdb.nrel.gov/) Source de données météorologiques utilisée par la plupart des outils ci-dessus. Vous devrez générer vos propres fichiers météo à partir des données.
-   (Gratuit) [Données RE2020](https://rt-re-batiment.developpement-durable.gouv.fr/documents-complementaires-a706.html)
-   (Gratuit) [La météo et le climat en Open Data](https://meteo.data.gouv.fr/), de Data Gouv Français
-   (Gratuit) **[Les fichiers de la TRACC]**(https://data.ademe.fr/datasets?q=prospectives&sort=createdAt%3A1&topics=2t1Cs5dpUmklGH5jL4GMe,fJZXrdcRGP), par l'ADEME, en partenariat avec Météo-France, le CSTB et la DHUP
-   (Gratuit) [Climate Data Store](https://cds.climate.copernicus.eu/), de Copernicus ECMWF
-   (Gratuit) [ClimateCharts.net](https://climatecharts.net/), Une application permettant de créer des cartes météorologiques pour des lieux du monde entier
-   (Gratuit) [PVGis](https://re.jrc.ec.europa.eu/pvg_tools/fr/), permet de fabriquer des TMY, (aide [par ici](https://joint-research-centre.ec.europa.eu/photovoltaic-geographical-information-system-pvgis/pvgis-tools/pvgis-typical-meteorological-year-tmy-generator_en))
-   (Gratuit) [Meteostat Developers](https://dev.meteostat.net/), une plateforme ouverte (API) qui fournit un accès gratuit aux données météorologiques et climatiques historiques
-   (Gratuit) [Shiny Weather Data](https://shinyweatherdata.com/), jeu de données de la réanalyse ERA5 fournit des estimations horaires d'un grand nombre de variables climatiques
-   (Gratuit) [current and future projected weather files for building simulations in 15 major cities distributed across 10 climate zones worldwide](https://www.wdc-climate.de/ui/q?hierarchy_steps_ss=WDTF_Annex80_build_v1.0&entry_type_s=Dataset)
-   (Gratuit) [ERA5 to EPW Converter](https://github.com/airboxlab/era5epw)

Outils d'analyse météorologique
----------------------

Liste d'outils pour "regarder" les fichiers météo, les comparer trouver les indicateurs...

- (Gratuit) [epwvis](https://mdahlhausen.github.io/epwvis/) Outil de visualisation et d'analyse des fichiers .epw.
- (Gratuit) [CBE Clima Tool](https://cbe.berkeley.edu/research/clima-tool/), Une application en ligne d'analyse et de visualisation du climat
- (Gratuit) [Comparaison et analyse de fichiers météo : EPW INSIGHTS](https://ehsan-rostami.github.io/epw-insights/)
- (Gratuit) [Andrew Marsh Software](https://andrewmarsh.com/software/), une serie d'outils en ligne pour regarder le climat (mais pas que)
- (Gratuit) [Excel pour EPW](https://docs.google.com/spreadsheets/d/12pb6s07p5Q084TZhsMbfmGp6d-lSirnp/edit?usp=drive_link&ouid=114621788229724270359&rtpof=true&sd=true), fichier excel pre-formaté pour analyser directement un .epw en faisant un copier-coller des valeurs
- (Gratuit) [WeatherSpark](https://weatherspark.com/) Merveilleux site de résumés climatiques graphiques et textuels.
- (Gratuit) [ClimaPlus](http://climaplusbeta.com/) Un outil de conception préliminaire avec des graphiques des conditions extérieures et intérieures pour les bâtiments à ventilation naturelle et à mode mixte.
- (Gratuit/Payant) [Ladybug](https://www.ladybug.tools/ladybug.html) Ladybug est un plugin environnemental gratuit et open source pour Grasshopper qui aide les concepteurs à créer une architecture respectueuse de l'environnement. La première étape est l'analyse des données météorologiques.
- (Gratuit/Payant) [Ladybug - Pollination](https://www.pollination.cloud/apps) maintenant en version en dehors de Rhinoceros3D
- (Gratuit) [Dragonfly](https://www.ladybug.tools/dragonfly.html) via UWG (voir plus haut) déformation de fichiers climatiques basés sur des données satellitaires, des paramètres de morphologie urbaine ou des scénarios de changements climatiques futurs.
- (Payant) [ClimateStudio](https://climatestudiodocs.com/docs/siteAnalysis.html), un logiciel d'analyse des performances environnementales rapide et précis pour le secteur de l'architecture, de l'ingénierie et de la construction (AEC).
- (Gratuit) [DView](https://beopt.nrel.gov/downloadDView) Un outil qui permet de visualiser et d'exécuter des statistiques de base sur les fichiers météorologiques. Développé par le NREL dans le cadre de la bibliothèque BeOpt.
- (Gratuit) [EnergyPlus - les logiciels auxiliaires](https://energyplus.net/), avec par exemple le Weather Converter program
- (Gratuit) [DegreeDays](http://www.degreedays.net/) - outil en ligne pour générer des degrés-jours de chauffage et de refroidissement.
- (Gratuit) [Indice de rigueur - Degrés-jours unifiés aux niveaux national, régional et départemental](https://www.statistiques.developpement-durable.gouv.fr/indice-de-rigueur-degres-jours-unifies-aux-niveaux-national-regional-et-departemental), les chiffres de l'état Français
- (Gratuit) [Calcul des DJU](https://cegibat.grdf.fr/simulateur/calcul-dju), via CEGIBAT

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
- DPV, Déficit de Pression de Vapeur de l’air

Rapports et articles pertinents
-----------------------------

-   ASHRAE Handbook of Fundamentals Chapter 14 Climatic Design Information.
-   [Does it Matter Which Weather Data You Use in Energy Simulations?](http://aceee.org/files/proceedings/1996/data/papers/SS96_Panel4_Paper19.pdf)
-   Drury B. Crawley. 1998. ["Which Weather Data Should You Use for Energy Simulations of Commercial Buildings?"](https://energyplus.net/sites/all/modules/custom/weather/weather_files/whichweatherdatashouldyouuseforenergysimulations.pdf) in ASHRAE Transactions, pp. 498-515, Vol. 104, Pt. 2. Atlanta: ASHRAE.
-   Wilcox, S., and W. Marion. 2008. Users manual for TMY3 data sets. Technical Report NREL/TP-581-43156. National Renewable Energy Laboratory, Golden, CO. Available at <http://www.nrel.gov/docs/fy08osti/43156.pdf>.
-   NREL. 2011. National solar radiation database, 1991-2010 update: User's manual. Technical Report NREL/TP-581-41364. National Renewable Energy Laboratory, Golden, CO. Available at [http:// rredc.nrel.gov/solar/old_data/nsrdb/1991-2010/](http://rredc.nrel.gov/solar/old_data/nsrdb/1991-2010/).
-   [Utilization of Climate Files Predicting Future Weather in Dynamic Building Performance Simulation](https://iopscience.iop.org/article/10.1088/1742-6596/2069/1/012070)
-   [Assembling Future Weather Files Including Heatwaves for Building Thermal Simulations](https://www.researchgate.net/publication/342686012_A_Methodology_for_Assembling_Future_Weather_Files_Including_Heatwaves_for_Building_Thermal_Simulations_from_the_European_Coordinated_Regional_Downscaling_Experiment_EURO-CORDEX_Climate_Data)
-   [Méthodologie pour la constitution d'un ensemble restreint de canicules](https://www.researchgate.net/publication/363090907_Methodologie_pour_la_constitution_d%27un_ensemble_restreint_de_canicules_issues_de_projections_climatiques_utilisable_pour_des_simulations_thermiques_dynamiques)
-   [La publication "Typical and extreme weather datasets for studying the resilience of buildings to climate change and heatwaves"](https://www.nature.com/articles/s41597-024-03319-8), avec code libre pour dupliquer la méthode
-   [Projections climatiques en France métropolitaine : quel jeu de données utiliser dans les analyses de risques climatiques ?](https://www.carbone4.com/publication-adaptation-donnees-climatiques)
- [Confort d’été au sein des bâtiments en conception : billets sur le positionnement d’EODD ingénieurs conseils](https://www.eodd.fr/rd-innovation-confort-dete-au-sein-des-batiments-en-conception-billets-sur-le-positionnement-deodd-ingenieurs-conseils/), les 2 premiers billets sur les fichiers météos
- [Climat et météorologie par Hypercube d'AREP](https://lhypercube.arep.fr/thematiques/donnees_climatiques/donnees_clim/), sur les sources de données météorologiques historiques, leurs origines, ainsi que les données météorologiques prospectives
- [Callendar Tuto](https://callendar.medium.com/tuto-r%C3%A9aliser-des-projections-climatique-pour-le-sc%C3%A9nario-4-c-du-plan-national-dadaptation-6529ab3d6522) : évaluer le besoin en climatisation avec un réchauffement de 4°C (ou comment réaliser des projections climatiques “TRACC”)

Traduire et analyser :

The urban heat island effect could be added to the weather datasets by using offline urban canopy tools like the Urban Weather Generator (UWG)[79](https://www.nature.com/articles/s41597-024-03319-8#ref-CR79),[80](https://www.nature.com/articles/s41597-024-03319-8#ref-CR80), the Surface Urban Energy and Water Balance Scheme (SUEWS)[81](https://www.nature.com/articles/s41597-024-03319-8#ref-CR81) module of the Urban Multi-scale Environmental Predictor (UMEP) GIS tool, or other similar urban canopy models[82](https://www.nature.com/articles/s41597-024-03319-8#ref-CR82). Urban canopy models can also be coupled with mesoscale models such as the Weather Research and Forecasting (WRF) Model[83](https://www.nature.com/articles/s41597-024-03319-8#ref-CR83),[84](https://www.nature.com/articles/s41597-024-03319-8#ref-CR84) or the Global Environmental Multi-scale (GEM) Model[85](https://www.nature.com/articles/s41597-024-03319-8#ref-CR85) for a better consideration of the urban boundary layer conditions[86](https://www.nature.com/articles/s41597-024-03319-8#ref-CR86). The UWG is an easy-to-use, computational inexpensive tool that directly outputs urban weather files. However, it assumes that the city’s urban fabric is homogeneous and that the city is surrounded by rural areas. This can make its results inaccurate for coastal cities or inhomogeneous urban fabrics[87](https://www.nature.com/articles/s41597-024-03319-8#ref-CR87),[88](https://www.nature.com/articles/s41597-024-03319-8#ref-CR88). UWG accuracy may also be limited by the simplified ways in which it calculates latent heat balance flux and urban canyon wind speed[80](https://www.nature.com/articles/s41597-024-03319-8#ref-CR80). Recently, new stand-alone UCM models have been developed that overcome some of the UWG limitations, such as the Stand-alone Urban Energy/Climate Model (SUECM)[89](https://www.nature.com/articles/s41597-024-03319-8#ref-CR89). City Fast Fluid Dynamics (CityFFD)[90](https://www.nature.com/articles/s41597-024-03319-8#ref-CR90) and the Vertical-city Weather Generator (VCWG)[91](https://www.nature.com/articles/s41597-024-03319-8#ref-CR91). Machine learning techniques were also used to interpolate weather data spatially[92](https://www.nature.com/articles/s41597-024-03319-8#ref-CR92),[93](https://www.nature.com/articles/s41597-024-03319-8#ref-CR93),[94](https://www.nature.com/articles/s41597-024-03319-8#ref-CR94).


Posts pertinents sur Unmet Hours (en anglais, liste à mettre à jour)
--------------------------

-   [12-month load calculation in EnergyPlus](https://unmethours.com/question/16146/12-month-load-calculation-in-energyplus/)
-   [What are the available sources for historical weather data?](https://unmethours.com/question/1/what-are-the-available-sources-for-historical-weather-data/)
-   [What is the best way to create an EPW weather file from real data?](https://unmethours.com/question/8598/what-is-the-best-way-to-create-an-epw-weather-file-from-real-data/)
-   [How to generate a DDY file for OpenStudio/Energyplus](https://unmethours.com/question/1662/how-to-generate-a-ddy-file-for-openstudioenergyplus/)
-   [OpenStudio weather file design days](https://unmethours.com/question/17053/openstudio-weather-file-design-days/)

Ressources de code pertinentes
-----------------------

-   [**Description du format de fichier EPW**](https://bigladdersoftware.com/epx/docs/8-9/auxiliary-programs/energyplus-weather-file-epw-data-dictionary.html), tout comprendre du format EPW chez Big Ladder
-   [pyepw](https://github.com/rbuffat/pyepw) - script python pour l'analyse des fichiers EPW, la version plus légère [Lightweight EPW](https://github.com/building-energy/epw) 
-   [ladybug parser](https://github.com/ladybug-analysis-tools/ladybug/blob/master/ladybug/epw.py) - script qui traite les fichiers epw en python pour Ladybug
-  [PVlib](https://pvlib-python.readthedocs.io/en/stable/user_guide/weather_data.html), qui permet de générer des données météos (surtout en lien avec les panneaux photovoltaiques)
-  [Meteostat](https://dev.meteostat.net/), fournit un accès gratuit aux données météorologiques et climatiques historiques
-  [pyThermalComfort](https://pythermalcomfort.readthedocs.io/en/latest/), paquet Python très complet (voir fonctions utilitaires). C'est une boîte à outils complète permettant de calculer les indices de confort thermique, les mesures de stress dû à la chaleur et au froid, et les réponses thermophysiologiques.

Conseils pour l'utilisation des données météorologiques
---------------------------

- Il faut toujours bien décrire le fichier utilisé avec des indicateurs (DJU, NH28, °C moyenne mensuelle, année, outil ou scénario, version météonorm...) et garder l'historique de sa fabrication
- Il faut toujours tracer le fichier météo pour s'assurer que les données sont propres. Il existe des problèmes connus avec les fichiers TMY3, par exemple Minneapolis.
- Donnez la priorité aux données les plus récentes, puis à l'emplacement le plus proche.
- Les simulations météorologiques qui contiennent des jours nettement plus extrêmes que les design days peuvent entraîner un sous-dimensionnement de l'équipement et des heures non couvertes.
- Utilisez les conditions de conception annuelles pour le chauffage et le refroidissement à partir des fichiers .ddy et ajoutez également les conditions de conception mensuelles pour le refroidissement. Ceci est important pour les bâtiments dont le pic de refroidissement est déterminé par le gain de chaleur solaire plutôt que par la température du bulbe sec, se produisant pendant les mois de l'intersaison avec un angle solaire plus faible.
- L'horizon 2050 n'est peut-être pas le plus pertinent ? : "Le réchauffement est assez semblable pour les différents scénarios sur l’horizon proche (jusqu’en 2040) puis il varie nettement selon le RCP considéré"

Ateliers, cours et ressources supplémentaires
-----------------------------------------------

-   [Climate HD](https://meteofrance.com/climathd), pas tant pour les données que pour la communication grand public
-   IBPSA USA webinar on [Weather Data for Energy Modeling](https://web.archive.org/web/20180331210429/http://www.formfollowsperformance.com/2016/01/webinar-weather-data-for-energy-modeling/)
-   [Autodesk Climate & Site Analysis Wiki](https://web.archive.org/web/20161119155023/http://sustainabilityworkshop.autodesk.com/buildings/climate-site-analysis) demonstrates a climate analysis. Autodesk Ecotect product is discontinued, so repeating this analysis will require another tool.
-   Diego Ibarra's [Climate Analysis Workshop slides](https://web.archive.org/web/20140511195223/http://www.gsd.harvard.edu/research/gsdsquare/Publications/ClimateAnalysisWorkshop.pdf)
-   [comprendre les DJU](https://www.linkedin.com/posts/meunierguillaume_dju-baestiment-teamneutralite-activity-6981114243764862976-vR_e/), post Linkedin de Guillaume Meunier
-   [Energieplus-lesite.be](https://energieplus-lesite.be/theories/climat8/ensoleillement-d8/), généralités sur l'environnement
-   [Une cartographie à l'échelle de la France](https://www.linkedin.com/posts/meunierguillaume_teamneutralite-teamarchi-activity-7196373734318907392-jw30?utm_source=share&utm_medium=member_desktop), post Linkedin de Guillaume Meunier
-   [Un peu de géographie Française](http://pluiesextremes.meteo.fr/france-metropole/Un-peu-de-geographie.html), explication par Météo-France des microclimats Français
-   [les tutos de Callendar](https://callendar.medium.com/)
-   [Hypercube AREP](https://lhypercube.arep.fr/thematiques/donnees_climatiques/donnees_clim/)
-   [Manifeste pour l’adaptation systématique du bâti aux vagues de chaleur](https://www.manifeste-batiment-durable.fr/), 7 bureaux d'études qui abordent le sujet

![](https://github.com/Alliages/meteo/blob/main/carte_bioclimatique_GM.jpg)

Contributeurs
------------

- [Guillaume Meunier](https://guillaume-meunier.fr/)
- Thibault Laconde
- Jérémy Ranty
- Lionel du Peloux
- Pierre Hormière
- Clément Gaillard

[les contributeurs d'origine](https://github.com/mdahlhausen/epwvis/wiki/Weather-Data-Wiki#contributors)

-   Matthew Dahlhausen
-   Stefan Gracik
-   Ken Takahashi
-   Neil Bulger
-   Parag Rastogi