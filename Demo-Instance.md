# Demo Deployment

The latest version is currently deployed to a GCP instance.

**XDS Webservices**
http://xds.thopap.de:8081/services

MLLP ITI-8:
xds.thopap.de:2575

The deployment use the default config settings, which mean that the public hapi server is used FHIR backend server.

## Instance details

The deployment use a [Google Cloud VM e2-micro](https://gcloud-compute.com/e2-micro.html) instance where the container deployment is used. The instance has 1GB RAM and 2vCPU  (1/8 shared physical core).