# Initial setup of Wibase-Suite on the local machine
## Download WBS Deploy
To host the WBS on you local machine 

<code>
* git clone https://github.com/wmde/wikibase-release-pipeline
* cd wikibase-release-pipeline/deploy 
* git checkout deploy-3 
</code>



Next, make a copy of the [configuration template](https://github.com/wmde/wikibase-release-pipeline/blob/main/deploy/template.env) in the wikibase-release-pipeline/deploy directory.

<code> cp template.env .env </code>

Before proceeding to the next step, there's an additional requirement: you need to add the following code snippet to each service in the docker-compose.yml file:

<code> platform: linux/amd64 </code>
see the example below
![image](https://github.com/user-attachments/assets/f4192e2a-1eba-4987-973b-9bba994d4dc8)
 

Afterwards, you start the composer file within the <code> wikibase-release-pipeline/deploy </code> using cmd:

<code> docker compose up --wait </code>

![image](https://github.com/user-attachments/assets/0233b4fc-e00d-44a6-b860-61ddd15b8440)


This command starts all the services defined in the docker-compose.yml file


docker compose up launches the services in your docker-compose.yml file (which could include databases, web servers, or other containers). The --wait flag tells Docker to wait for the services to be fully initialized and ready before completing the command.

Once all services are up, you will see an output indicating the status of each container, with most of them showing as "Healthy"
![image](https://github.com/user-attachments/assets/3a09180d-2599-4b3f-9bb3-4666bbc203e8)



Once all the services are up and running with Docker Compose, each service will typically be accessible internally through the internal network created by Docker Compose. 

Docker Compose automatically creates a default network for the containers and assigns them service names that can be used as hostnames to access the services.


On the other hand, If you need to stop the services for any reason, make sure you are in the wikibase-release-pipeline/deploy directory, then run the following command to bring down the Docker Compose services:

<code> docker compose down  </code>



If the services are in "Healthy state" then you can access all the services at:
* Wikibase, e.g., "wikibase.example.com"
* QueryService, e.g., "wdqs-frontend.example.com"
* QuickStatements, e.g., "quickstatements.example.com"
