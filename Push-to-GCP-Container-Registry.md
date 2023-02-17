
### Pushing to GCP Container Registry
- [Detailed instructions](https://cloud.google.com/container-registry/docs/pushing-and-pulling?authuser=2&_gl=1*1uf902o*_ga*MTM3MDU0MTE5LjE2NjExODU3NDc.*_ga_WH2QY8WWF5*MTY3MjQyNjQxNi4xNC4xLjE2NzI0MjY1MjcuMC4wLjA.&_ga=2.206550099.-137054119.1661185747#pushing_an_image_to_a_registry)
- [GCP docker authentication instructions](https://cloud.google.com/container-registry/docs/advanced-authentication#linux-macos)

- You must first create an image tag to be able to push to the GCP Container Registry. 
     Use the following command to do so.
`docker tag 2bba0efad4c0 us.gcr.io/tapit-development-7f863/tapit-service:latest`
    Make sure to change the image id after 'tag' to your most recent docker image on your local machine.
 
- You will need to authenticate with your personal service account in GCP. 
   Use the following command to do so.
`cat docker_push_service_account.json | docker login -u _json_key --password-stdin https://us.gcr.io`

- For Windows use the following command in PowerShell running as admin.
`Get-Content docker_push_service_account.json | docker login -u _json_key --password-stdin https://us.gcr.io`
 
- To push your latest local docker image use the following command
`docker push us.gcr.io/tapit-development-7f863/tapit-service:latest`

- To pull an image from the registry use the following command
`docker pull us.gcr.io/tapit-development-7f863/tapit-service:latest`

- To check the images from the registry use the following command
`gcloud container images list-tags us.gcr.io/tapit-development-7f863/tapit-service`