WIKI Données Météo
=================

Une série de liens, outils et informations autour des fichiers météo pour une utilisation dans les modélisations thermiques, énergétiques ou de confort du bâtiment ou des espaces urbains (EPW)
Commencé sur la base d'un Copier-coller de la page [EN] de Matthew Dahlhausen [original](https://github.com/mdahlhausen/epwvis/wiki/Weather-Data-Wiki/)

Why we care about weather
-------------------------

-   Appropriate design and HVAC system selection
-   Right-sizing HVAC equipment
-   Comfort, both indoors and outdoors
-   Accounting for climate change and future weather conditions
-   Accounting for urban environments
-   Design for resiliency

Types of weather files
----------------------

-   Design Days (.ddy) Design weather days used for sizing HVAC equipment.
-   TMY, TMY2, TMY3 (.epw) Typical Meteorological Year weather files. TMY3 is the most common, and represents an average of 30 years of weather for a given location. Used for energy simulations for energy efficiency improvements.
-   TMY3, TMY5, TMY7, TMY10 (.epw) Typical Meteorological Year weather files, but from the last 3, 5, 7, or 10 years. The '3' in TMY3 has a different meaning in this case. Useful for near term design and localized energy efficiency estimates.
-   XMY (.epw) Extreme Meteorological Year weather files, similar to TMY but taking extreme weather instead of average or representative weather. Useful for resiliency simulation and guaranteeing net zero energy operation even in extreme years.
-   AMY (.epw) Annual Meteorological Year weather files. Weather from a specific year, used for calibrating an energy model.

Design Day Weather
------------------

-   [ASHRAE Climatic Design Conditions 2009/2013/2017](http://ashrae-meteo.info/)
-   ASHRAE 2017 Design Conditions Definitions in E+ format: [Annual](http://energyplus.helpserve.com/Knowledgebase/Article/View/145), [Monthly](http://energyplus.helpserve.com/Knowledgebase/Article/View/146)
-   ASHRAE 2013 Design Conditions Definitions in E+ format: [Annual](http://energyplus.helpserve.com/knowledgebase/article/View/129/47/design-conditions-definitions-annual-for-all-ashrae-2013-design-condition-locations), [Monthly](http://energyplus.helpserve.com/knowledgebase/article/View/130/47/design-conditions-definitions-monthly-all-regions-for-all-ashrae-2013-design-condition-locations)
-   ASHRAE 2009 Design Data .ddy files are distributed with TMY3 data for that location, if available.

Future weather files
--------------------

Climate change is moving fast enough that TMY3 datasets will no longer be valid for loads or energy modeling several decades out. Future weather is predicted by using a global circulation model (GCM) at fine resolution, and simulating future weather.

There are two ways to generate future weather files. *Morphing* approaches use an existing weather file and shift each hourly temperature up by a fixed amount, and then adjust humidity accordingly properties . *Probabilistic* approaches use a weather simulator to generate an ensemble of future weather files and then pick representative ones from the ensemble. Probabilistic approaches capture how climate change influences the length and severity of heat waves, droughts, cold spells, and other weather and is the preferred approach.

-   ($, Free if you provide data) [Indra](https://github.com/paragrastogi/SyntheticWeather) Create synthetic weather time series from a short weather record of at least one year.

-   ($) [WeatherShift](http://www.weather-shift.com/) Generates future weather files for 250 cities at 2020, 2050, and 2080, and will soon have design days as well. It makes these files from the TMY3 file by a scaling factor derived from 14 GCM models running the RCP 8.5 scenario of the IPCC.

-   (Free) [CCWorldWeatherGen](http://www.energy.soton.ac.uk/ccworldweathergen/) The climate change world weather file generator (CCWorldWeatherGen) allows you to generate climate change weather files for world-wide locations ready for use in building performance simulation programs.

-   (Free, Data only*) [NARCCAP](http://www.narccap.ucar.edu/) Future weather data for different climate scenarios. Need to translate into .epw format.

-   From ASHRAE HOF 2013:

    -   The results, averaged over all locations,are as follows:
        -   The 99.6% annual dry-bulb temperature increased 2.74°F
        -   The 0.4% annual dry-bulb increased 1.42°F
        -   Annual dew point increased by 0.99°F
        -   Heating degree-days (base 65°F) decreased by 427°F-days
        -   Cooling degree-days (base 50°F) increased by 245°F-days

Urban climate weather adjustments
---------------------------------

-   (Free) [Urban weather generator](http://urbanmicroclimate.scripts.mit.edu/index.php). Also [available on Github](https://github.com/hansukyang/UWG_Matlab). (requires Matlab)

Weather file sources
--------------------

-   (Free) [epwmap](http://mostapharoudsari.github.io/epwmap/), a global map version of freely available weather data, including the [EnergyPlus Weather Data](https://energyplus.net/weather)
-   (Free) [OneBuilding.org](http://climate.onebuilding.org/)
-   (Free) [Localized Actual Meteorological Year Files](https://energysystems.mech.utah.edu/laf/)
-   ($) [Weather Analytics](http://www.weatheranalytics.com/wa/) - sells AMY, TMY3, TMY5, TMY7, TMY10 and XMY data (*must purchase through IES-VE*). Location specific; does not have to be a commercial weather station location.
-   ($) [White Box Technologies](http://weather.whiteboxtechnologies.com/)
-   ($) [Weather Source](http://weather-source.com/)
-   ($) [WeatherShift](http://www.weather-shift.com/) Purchase future weather data using a morphing approach
-   ($) California Climate zone weather is available in the T24 data distributed with CBECC-COM.
-   (Free/$) [WeatherUnderground](https://www.wunderground.com/weather/api) has historical weather data going back several years for many stations. There is an API which is free for 500 API calls per day with a max of 10 per minute. You can make your own script to fetch data, see: [this stackexchange post](http://opendata.stackexchange.com/questions/4242/historical-weather-data) for an example.
-   (Free) [National Solar Radiation Database](https://nsrdb.nrel.gov/) Weather data source used by most tools above. You'll need to generate your own weather files from the data.

Weather analysis tools
----------------------

-   (Free) [epwvis](https://mdahlhausen.github.io/epwvis/) Visualization and analysis tool for .epw files.
-   (Free) [epwvis-compare](http://jess.ensims.com/epw_compare.html) epwvis, but compares weather files.
-   (Free) [WeatherSpark](https://weatherspark.com/) Wonderful site for graphical and textual climate summaries.
-   (Free) [ClimaPlus](http://climaplusbeta.com/) An early design tool with graphics for outdoor and indoor conditions for naturally-ventilated and mixed-mode buildings.
-   (Free) [Ladybug](http://www.grasshopper3d.com/group/ladybug) Ladybug is a free and open source environmental plugin for Grasshopper to help designers create an environmentally-conscious architectural design. The first step is weather data analysis.
-   (Free) [Dragonfly](https://github.com/chriswmackey/Dragonfly) Warp climate files based on either satellite data, urban morphology parameters, or future climate change scenarios.
-   (Free) [DView](https://beopt.nrel.gov/downloadDView) A tool that can view and run basic statistics on weather files. Developed by NREL as part of BeOpt library.
-   (Free) [ClimateConsultant](http://www.energy-design-tools.aud.ucla.edu/climate-consultant/request-climate-consultant.php) - standalone software for generating many design options for weather files. [Architects seem to really like](http://www.aiatopten.org/) the design strategies overlay on the psychrometric chart.
-   (Free) [Elements](http://bigladdersoftware.com/projects/elements/) Elements is a free, open-source, cross-platform software tool for creating and editing custom weather files for building energy modeling.
-   (Free) [klimmat](http://epw.klimaat.ca/) - pdf report based on .epw weather files across the globe.
-   (Free) [DegreeDays](http://www.degreedays.net/) - online tool for generating heating and cooling degree days. Only goes back 36 months for monthly data. If you want to go back farther, go to the source:
-   (Free) [Weather Underground](https://www.wunderground.com/) - Despite the name, this site has lots of above-ground weather data for lots of hyper-local locations, extending back for as long as a station has existed. Good visualizations too.
-   (Free) [LMNts architects](https://web.archive.org/web/20151114233208/http://lmnarchitects.com/tech-studio/wp-content/uploads/sites/4/2014/04/Climate/epw-6hour.html) parallel coordinates for analyzing components of weather data.
-   (Free) [ODS Wind Rose](https://www.ods-engineering.com/tools/weather/) Generates wind roses from an .epw file and generates a downloadable .pdf report.
-   ($) [Climate Tool](http://www.climate-tool.com/en/links.html) Lots of cool tools for climate analysis, similar to ClimateConsultant, but with some more features. Calculate potential for heating/cooling strategies, including: natural ventilation, night cooling, evaporative cooling, passive solar heating, and passive solar cooling.
-   ($) IES excel macro

Types of weather analysis and graphics
--------------------------------------

-   line chart
-   heat map
-   psychrometric chart
-   area plot (cold, comfortable)
-   solar stereogram
-   windrose
-   Mahoney analysis
-   universal thermal comfort index (UTCI)
-   thermal autonomy

Relevant reports and articles
-----------------------------

-   ASHRAE Handbook of Fundamentals Chapter 14 Climatic Design Information.
-   [Does it Matter Which Weather Data You Use in Energy Simulations?](http://aceee.org/files/proceedings/1996/data/papers/SS96_Panel4_Paper19.pdf)
-   Drury B. Crawley. 1998. ["Which Weather Data Should You Use for Energy Simulations of Commercial Buildings?"](https://energyplus.net/sites/all/modules/custom/weather/weather_files/whichweatherdatashouldyouuseforenergysimulations.pdf) in ASHRAE Transactions, pp. 498-515, Vol. 104, Pt. 2. Atlanta: ASHRAE.
-   Wilcox, S., and W. Marion. 2008. Users manual for TMY3 data sets. Technical Report NREL/TP-581-43156. National Renewable Energy Laboratory, Golden, CO. Available at <http://www.nrel.gov/docs/fy08osti/43156.pdf>.
-   NREL. 2011. National solar radiation database, 1991-2010 update: User's manual. Technical Report NREL/TP-581-41364. National Renewable Energy Laboratory, Golden, CO. Available at [http:// rredc.nrel.gov/solar/old_data/nsrdb/1991-2010/](http://rredc.nrel.gov/solar/old_data/nsrdb/1991-2010/).

Relevant Unmet Hours posts
--------------------------

-   [12-month load calculation in EnergyPlus](https://unmethours.com/question/16146/12-month-load-calculation-in-energyplus/)
-   [What are the available sources for historical weather data?](https://unmethours.com/question/1/what-are-the-available-sources-for-historical-weather-data/)
-   [What is the best way to create an EPW weather file from real data?](https://unmethours.com/question/8598/what-is-the-best-way-to-create-an-epw-weather-file-from-real-data/)
-   [How to generate a DDY file for OpenStudio/Energyplus](https://unmethours.com/question/1662/how-to-generate-a-ddy-file-for-openstudioenergyplus/)
-   [OpenStudio weather file design days](https://unmethours.com/question/17053/openstudio-weather-file-design-days/)

Relevant code resources
-----------------------

-   [EPW file format description](https://bigladdersoftware.com/epx/docs/8-9/auxiliary-programs/energyplus-weather-file-epw-data-dictionary.html)
-   [pyepw](https://github.com/rbuffat/pyepw) - python script for parsing EPW files
-   [ladybug parser](https://github.com/ladybug-analysis-tools/ladybug/blob/master/ladybug/epw.py) - script that processes epw files in python for Ladybug
-   [empsy](http://klimaat.ca/emspy/) - make your own weather files by simulating the world!
-   [epwvis](https://github.com/mdahlhausen/epwvis) - javascript for parsing EPW files

Tips for using weather data
---------------------------

-   Always plot it to make sure the data is clean. There are some known issues with TMY3 files, e.g. Minneapolis
-   Prioritize data that is most recent, then the nearest location.
-   Simulation weather that contains days that are substantially more extreme than the design days may lead to undersized equipment and unmet hours.
-   Use annual design conditions for both heating and cooling from the .ddy files and add monthly cooling design conditions as well. This is important for buildings that have peak cooling driven by solar heat gain rather than dry bulb temperature, occurring in shoulder season months with a lower solar angle.

Workshops, coursework, and additional resources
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