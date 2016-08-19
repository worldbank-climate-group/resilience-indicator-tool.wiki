## Operating system dependencies

Image magik, node, miniconda3

### To install the application:

#### World version

    git clone https://github.com/worldbank-climate-group/resilience-indicator-tool.git world
    cd world
    npm install
    cd preprocess
    npm install
    ./index.js --config world/config.js --web
    cd ..
    grunt build
    pm2 start bin/www --name world

#### Running the application
Uses pm2 process

