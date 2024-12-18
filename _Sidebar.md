Now, we need to disable HTTPS routing since it's not required for our local instance. Disabling it will also simplify the setup process for running OpenRefine on top of Wikibase and linking them.

To disable HTTPS routing, you need to uncomment the following code snippets in the docker-compose.yml file:
 - under the service  wikibase, under the labels section, uncomment these lines:
     <code> #- "traefik.http.routers.wikibase.entrypoints=websecure"
      #- "traefik.http.routers.wikibase.tls.certresolver=letsencrypt" </code>

  - under the service    wdqs-frontend > labels (uncomment these):
      <code> #- "traefik.http.routers.wdqs-frontend.entrypoints=websecure"
      #- "traefik.http.routers.wdqs-frontend.tls.certresolver=letsencrypt" </code>


  - under the service    traefik > command (remove everything) and replace it with:
 <code>
      - "--api.insecure=true"
      - "--providers.docker=true"
      - "--providers.docker.exposedbydefault=false"
      - "--entryPoints.web.address=:80"
 </code>
![image](https://github.com/user-attachments/assets/7cd7d1e6-4763-4927-80da-1696e2ae72d6)




