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

Ideally there is a one-to-one relationship between ```id``` in the DataFrame and ```ISOCodes``` in the provided shapefile. Ideally the shapefile should be edited to ensure uniqueness of the ```ISOCodes``` attribute.
