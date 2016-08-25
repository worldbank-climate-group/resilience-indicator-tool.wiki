### The preprocess script usage
```
Usage: index.js [--config config.js, --clean, --clean-web, --svg, --web, --topojson]

Options:
  --config, -c       The preprocess configuration file                 [string]
  --svg, -s          Generate standalone svg file                      [boolean]
  --clean            Remove all generated files from the current directory
                                                                       [boolean]
  --clean-web, --cw  Remove all generated files from the web folders   [boolean]
  --web              Generate files required for web visualization     [boolean]
  --topojson         Generate a topojson file                          [boolean]
  --merge-model, -m  Merge map and model data into single topojson file[boolean]
  --help             Show help                                         [boolean]
```

To generate the web files for the **world** instance of the model, change to the ```preprocess``` directory:

    $ cd preprocess
    $ ./index.js --clean-web
    $ ./index.js --config world/config.js --web

### Preparing input DataFrame CSV's

Each DataFrame to be used as input to the tool **MUST** have two mandatory fields: ```name``` and ```id```. The ```name``` field is used as a label to display the name of the country/region in the user interface. The ```id``` field is used to join the DataFrame to the provided map. An example of a correctly prepared data frame can be found at [df.csv](https://github.com/worldbank-climate-group/resilience-indicator-tool/blob/master/preprocess/world/df.csv)


### Preparing the map

Ideally there is a _one-to-one_ relationship between ```id``` in the DataFrame and ```ISOCodes``` in the provided shapefile. Ideally the shapefile should be edited to ensure uniqueness of the ```ISOCodes``` attribute. For example, the **WB_CountryPolys.shp** for the world version of the tool contains multiple entries for **USA**. ```ISOCodes``` for entries in the shapefile that are not required should be modified to ensure a single entry for USA. [QGIS](http://www.qgis.org/en/site/) is a good tool for this, or possibly the same result could be achieved by editing the **WB_CountryPolys.dbf** file in a spreadsheet editor.


### The preprocess config file

The preprocess script uses a configuration file to generate the artefacts for a particular version of the _Resilience Indicator Tool_. Each version of the tool should have its own subfolder in the _preprocess_ folder, for example ```preprocess/world``` or ```preprocess/phl_demo```. Typically, the version subfolder will contain the following files:

  - the preproces configuration file (_config.js_)
  - the dataframe in csv format
  - a ```shp``` subfolder containing the maps for the project in shapefile format
  - the ```inputs_info.csv``` file
  - the python resilience compute function
  - a web_config.json file which provides configuration for the web app
