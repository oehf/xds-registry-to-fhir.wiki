# Demo Deployment

The latest version is currently deployed to a GCP instance.

**XDS Webservices**
https://xds.thopap.de/services

MLLP ITI-8:
xds.thopap.de:2575

The deployment use the default config settings, which mean that the public hapi server is used FHIR backend server.

## Instance details

The deployment use Google Cloud Run with 1GB RAM and 1vCPU. Please note that instance use request based scaling and can cause a small delay.