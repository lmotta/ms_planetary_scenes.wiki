<!-- IBAMA logo -->
[ibama_logo]: http://upload.wikimedia.org/wikipedia/commons/thumb/8/81/Logo_IBAMA.svg/150px-Logo_IBAMA.svg.png
<!-- Prevfogo logo -->
[prevfogo_logo]: https://github.com/lmotta/ms_planetary_scenes/blob/main/resources/prev-fogo-logo.png?raw=true
[![ibama_logo]](http://www.ibama.gov.br) ![prevfogo_logo]
# Notebook for use images inside the [Microsoft Planetary Computer](https://planetarycomputer.microsoft.com/)  
JupyterLab "CPU - Python" Enviroment  
## Clone this repository: ##  
* **Menu: File-> Open from URL...**  
https://raw.githubusercontent.com/lmotta/ms_planetary_scenes/main/clone_ms_planetary_scenes.ipynb  
* **Run clone_ms_planetary_scenes.ipynb**  
It will be clone this repository in '~/PlanetaryComputerExamples_prevfogo'  
## Usage the scenes_process.ipynb notebook: ##  
* **Open '~/PlanetaryComputerExamples_prevfogo/scenes_process.ipynb'**  
  * It is cool use how application by Voilà (need enable Voilà plugin)  
![voila_r](https://user-images.githubusercontent.com/193559/218657793-5e782418-a165-4610-9385-0a7c0c2ec74e.png)
* **Application**  
![app](https://user-images.githubusercontent.com/193559/218654479-62077029-cc1f-47ec-8904-f238572b115b.png)
* **Features**  
  * Search scenes:
    * Dates range: Initial and End
    * Collections: Select collections
    * Rectangle: Draw a rectangle in map (define the AOI)
    * **Results**:
      * Create the set of scenes by date (using for Scenes widget in Map) - Valid scenes
      * If find error, create the Error scenes
      * Can show the table of Valid scenes (selected by date) or Error scenes
  * Geojson:
    * Upload: Geojson file.
      * Need keys: FeatureCollection, name and features
      * CRS: WGS 84 (EPSG 4326)
    * Select field: Field for find a feature
    * Select value: The attribute value using for define the feature that will be added in Map
    * Remove Geojson: Remove the Geojson layer
  * Scenes:
    * Choose the date of the scenes to add them to the Map
    * Can use the Play for change date automatic
  * Magnifying:
    * Magnifying glass able to display a portion of the map with other image with diferent zoom
    * Select satellite image provider: Google or Esri. Use -- None -- for disable this tool
    * Offset Zoom: The level to sum for current map zoom
    * When has selected image provider the mouse clik enable/disable this tool
