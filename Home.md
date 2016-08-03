App folder: ovsdbrest

How to compile:

- cd onos-app-samples/ovsdbrest
- mvn clean install

How to install:

- Assuming there is an instance of onos up and running at address y.y.y.y
- Use the following command in a terminal from the app folder (ovsdbrest):

	**onos-app y.y.y.y reinstall target/onos-app-ovsdbrest-1.7.0-SNAPSHOT.oar**

this will upload the app bundle into onos. Such command is available when setting up the environment for building the onos source code (such as ONOS_ROOT env variable)

How to activate:

- Enter in the onos cli and type: 

	**app activate org.onosproject.ovsdbrest**

- To check that the app has been activated type **log:display** from the onos cli

Launch app config file:

- from a unix terminal go to the folder where the ovsdbrest.json file is located, open the file and set your ovsdb nodes, then type type

	**curl --user onos:rocks -X POST -H "Content-Type: application/json" http://<onos-ip>:8181/onos/v1/network/configuration/ -d @ovsdbrest.json**

Assuming your onos username and password are the default (onos and rocks)

In the onos cli checks if everything is okay with log:display. The config file contains one or more ovsdb node end-points, when it is pushed to onos, the app will start contacting the ovsdb nodes and you should see some related logs from the onos cli

If everything is ok, try the following api with your favorite rest client

**POST http://<onos-ip>:8181/onos/network/ovsdb/bridge**

with request body:
{
	"ovsdbIp" : "x.x.x.x",
	"bridgeName" : "br-test"
} 

check if the bridge has been created in the machine at x.x.x.x address

