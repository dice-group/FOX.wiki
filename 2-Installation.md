##Requirements
Java 8, Maven 3, graphviz (for JavaDoc only)

##Installation
:one: Clone the latest version: `git clone -b master https://github.com/AKSW/FOX.git`

:two: Build the release: `./build.sh`.

(In case you don't want to install graphviz, simple build FOX without Java Doc with: `mvn clean package`)

:three: Go into the `release` folder and rename `fox.properties-dist` to `fox.properties` and change the file to your needs. 

:four: Start the server on port 4444 with 5 instances: `./run.sh`

Edit `run.sh` to change the port, change the value of `org.aksw.fox.web.Server.poolsize` in `fox.properties` to set the amount of instances of Fox that the server will hold (one instance needs around 2G of memory).

:five: Stop the server: `./close.sh`