# Preparing the Web Application

A number of steps are required to set up a new version of the model.

### Prepare the input DataFrame CSV

Each DataFrame to be used as input to the tool **MUST** have two mandatory fields: ```name``` and ```id```. The ```name``` field is used as a label to display the name of the country/region in the user interface. The ```id``` field is used to join the DataFrame to the provided map. An example of a correctly prepared data frame can be found at [df.csv](https://github.com/worldbank-climate-group/resilience-indicator-tool/blob/master/preprocess/world/df.csv).  In addition, the input DataFrame **MUST** contain the output data in order to generate the output distributions.


### Prepare the map

There **MUST** be a _one-to-one_ relationship between ```id``` in the DataFrame and ```ISOCodes``` in the provided shapefile. The shapefile should be edited to ensure the uniqueness of the ```ISOCodes``` attribute. For example, the **WB_CountryPolys.shp** for the world version of the tool contains multiple entries for **USA**. ```ISOCodes``` for entries in the shapefile that are not required should be modified to ensure a single entry for USA (for example). [QGIS](http://www.qgis.org/en/site/) is a good tool for this, or possibly the same result could be achieved by editing the **WB_CountryPolys.dbf** file in a spreadsheet editor.


### Configure the application

Preprocess scripts are used to generate the artefacts for a particular version of the _Resilience Indicator Tool_. Each version of the tool should have its own subfolder in the _preprocess_ folder, for example ```preprocess/world``` or ```preprocess/phl_demo```. Typically, each subfolder will contain the following files:

  - the preproces configuration file (_config.js_)
  - the dataframe in csv format (containing input and output data)
  - a ```shp``` subfolder containing the maps for the project in shapefile format
  - the ```inputs_info.csv``` file
  - the python resilience compute function (```res_ind_lib.py```)
  - a ```web_config.json``` file which provides configuration for the web app

#### config.js

The _config.js_ file should be self explanatory. Only the following elements may need to be changed:
- **web_config**: path to the web_configuration file
- **inputs**: the dataframe, the inputs info file,  the compute function
- **outputs**: an array of outputs
- **output_minimap_colors**: the colors to use for the minimap map switchers
- **layers**: configures the input layers for the map
    - **model_features**: configures the generation of topojson from the input shapefiles
- **map**: configures the UI map
    - **simplify_poly**: simplification parameter for polygons
    - **simplify_line**: simplification parameter for lines
    - **projection**: the projection to use for the map (see [here](https://github.com/d3/d3-geo-projection/))
- **svg/styles**: configures the styling for the UI map layers

#### web_config.json

The **web_config.json** file configures the behaviour of the web interface. This file is copied to the **conf** folder of the application by the preprocess script.

- **outputs**: configures the outputs
    - **descriptor**: The output title
    - **gradient**: gradient to use for colors in output distributions
    - **number_type**: the output number type (usually %)
    - **precision**: the precision for output values
- **inputs**: an array of input names to use for input distributions
- **inputs_info**: the inputs info file to use
- **default_input**: the input to select by default_input
- **default_output**: the output to select by default_output
- **default_feature**: the feature to select by default_feature (use the feature ID)
- **model_data**: the model data csv file to use
- **model_function**: the fully qualified name of the compute function
- **map**: the map width and height in the UI

### Running the preprocess script

The preprocess script lives at _preprocess/index.js_. Running ```./index.js --help``` will produce the following output:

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

To generate the web files for the **world** instance of the model, make the required changes to the configuration files described above. Then change to the ```preprocess``` directory and run the following commands:

    $ ./index.js --clean
    $ ./index.js --clean-web
    $ ./index.js --config world/config.js --web

## Starting the application

To start the application change to the application root folder (from preprocess folder):

    $ cd ../
    $ grunt build
    $ . source activate resilience_model

    # restart automatically when any of these filetypes change
    $ nodemon bin/www -e html,js,json,css,py

Navigate to ```localhost:3000``` in your web browser.
