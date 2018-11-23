# Setting up Helios on Windows Server 2016

This is a guide specifically for setting up a production ready Helios server on Windows Server 2016.

This may work on older/newer versions of Windows Server, but hasn't been tested with them.

## Install Node.JS and MongoDB

Helios is written in JavaScript and runs best on Node.JS 10. Let's get started by installing this version of node:

Open Internet Explorer, go to https://nodejs.org/ and download version 10 of node. Currently this is the version marked as LTS, but make sure to double check before downloading. After the download has completed run the Setup using the default options.

Helios uses MongoDB as its database. MongoDB is a powerful NoSQL database that supports advanced features like sharding and master/slave replication. For our purpose we will simply install an isolated local database.

Head to https://www.mongodb.com/download-center/community and download the latest stable version 4. After the download has completed run the setup the the default "Complete" options.



Download the latest stable version 4 of MongoDB and run the setup.

Download Helios as a .zip file and extract it into an installation location of your choosing. Make sure that it is a location that can be written to. (Not `C:/Program Files/...`)

Open the helios-master folder and adjust your configuration as described in the "Getting Started" guide, but do not run the start command in the command line.

Next go ahead, and open a command line in the helios-master folder by shift-rightclicking in this folder and then select "Open Command Prompt here". Type `npm run build` and then press enter. You can close the console window once it has finished building. (Takes roughly two minutes on a decent server)