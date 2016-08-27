## Install operating system dependencies

    sudo apt-get install imagemagick
    sudo apt-get install nodejs
    sudo apt-get install npm
    npm install nodemon -g
    npm install pm2@latest -g

Install **miniconda3** as per instructions [here](http://conda.pydata.org/miniconda.html).

### Install the Resilience Indicator Tool

#### To install _world_ version

    git clone https://github.com/worldbank-climate-group/resilience-indicator-tool.git world
    cd world
    npm install
    cd preprocess
    npm install
    ./index.js --config world/config.js --web
    cd ..
    grunt build

#### To install _phl_demo_ version

    git clone https://github.com/worldbank-climate-group/resilience-indicator-tool.git phl
    cd phl
    npm install
    cd preprocess
    npm install
    ./index.js --config phl_demo/config.js --web
    cd ..
    grunt build

#### Install conda environment

    conda env create -f conda.yml


#### Running the application

    . activate resilience_model
    pm2 start bin/www --name world | phl

If you want to run both versions simultaneously, change the port number in either ```world/bin/www``` or ```phl/bin/www```, for example to ```3001```
