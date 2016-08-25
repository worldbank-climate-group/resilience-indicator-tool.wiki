## Install operating system dependencies

    sudo apt-get install imagemagick
    sudo apt-get install nodejs
    sudo apt-get install npm
    npm install pm2@latest -g

Install miniconda3 as per instructions [here](http://conda.pydata.org/docs/install/quick.html)

### Install the Resilience Indicator Tool

#### Install world version

    git clone https://github.com/worldbank-climate-group/resilience-indicator-tool.git world
    cd world
    npm install
    cd preprocess
    npm install
    ./index.js --config world/config.js --web
    cd ..
    grunt build

#### Install conda environment

    conda env create -f conda.yml


#### Running the application
Uses pm2 process

