# Deployment options
The XDS-registry-to-fhir app is packaged as a single jar, containing a [Tomcat](https://tomcat.apache.org/) runtime. To simplify the whole setup, the app is packaged with a JAVA runtime in a docker container and published to:
https://hub.docker.com/r/thopap/xds-registry-to-fhir

# Application configuration properties

The following application properties can be used to adjust the application behavior by setting them either in a application.properties or by setting the corresponding environment variable.

| Property Name <br> (Environment Variable)   |  Description | Default |
|----------|------|------|
| fhir.server.base <br> (FHIR_SERVER_BASE) | Endpoint of the FHIR R4 Server that will be used as backend |http://hapi.fhir.org/baseR4 |
| server.port <br> (SERVER_PORT)   | Server HTTP port. | 8081 |
| xds.defaultHash <br> (XDS_DEFAULT_HASH) | In case the FHIR DocumentReference do not has a hash, use this as default when mapping to XDS. For documents registered by this implementation, this should never be the case. | 0000000000000000000-<br>000000000000000000000 |
| fhir.server.profile.bootstrap <br> (FHIR_SERVER_PROFILE_BOOTSTRAP) | If `true`, server will upload MHD relevant resources (StructureDefinition) to the FHIR server to allow validation. | false |
| xds.repositoryEndpoint.\<OID\> <br> (XDS_REPOSITORY_ENDPOINT_<br><OID_with_underscore>) | For each connected XDS Repository, there must be a configuration which Map the repsitory OID to a http Endpoint pattern, where some remote client can get the binary content. The URL should contain a placeholder `$documentUniqueId` which will be filled by this xds-fhir server. | http://gazelle/binary2/$documentUniqueId |
| xds.unknownRepositoryId <br> XDS_UNKNOWN_REPOSITORY_ID | In case the FHIR DocumentReference contain a http endpoint that can not be mapped to on of the configured repostories, use this a fallback. | 2.999.1.2.3 |
| ipf.atna.auditEnabled <br> (IPF_ATNA_AUDIT_ENABLED)   | Enable ATNA audit. | true |
| ipf.atna.mock.enabled <br> (IPF_ATNA_MOCK_ENABLED)   | Enable ATNA mock actuator endpoint (exposed on /actuator/atna) <br> Disable Mock to send ATNA event to a "real" ATNA server. | true |
| ipf.atna.mock.recent <br> (IPF_ATNA_AUDIT_RECENT)   | Limit the number ATNA message to the most recent "n". | 20 |
| xds.xua.enabled <br> (XDS_XUA_ENABLED)  | Enable the enforcement of SAML token's within the request. | false |
| xds.xua.trusted-identity-provider-certificates <br> (XDS_XUA_TRUSTED_IDENTITY_<br>PROVIDER_CERTIFICATES)  | If XUA enforcement is enabled, <br>you have to configure the path the trusted CA (pem file format). | <empty> |