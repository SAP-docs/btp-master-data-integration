<!-- loio973dedf292e74b15b744aed1aaf2eb11 -->

# Audit Logging Events

SAP Master Data Integration service produces audit logs for the events below.

-   Security events
    -   Unauthorized access
        -   `AuthorizationError: Missing scope [required scope] for tenant: [identity zone id]` 

    -   Authentication error
        -   `No system found for service instance: [service instance id]` 
            -   This can happen if a valid JWT is used by a client that either \(a\) has not been recognized by the interface of SAP Master Data Integration that it is trying to communicate with, or \(b\) whose access was revoked in the past, for example, by deleting the respective SAP Master Data Integration service instance.


    -   Usage of Delta Token API
        -   `A delta link has been generated using the delta token API for tenant: [delta link] \n for System: [system id]` 
            -   When this API is used, there is a risk of loss of consistency in the data read by the client that uses it.



-   Read-access to sensitive personal data
    -   When reading local IDs in Key Mapping API.
    -   When reading fields containing potentially sensitive personal data, as defined by ODM or set via `isPotentiallySensitive` flag in Extensions, via Events API or Snapshot API.

-   Configuration change
    -   Extensions
    -   Filters
        -   `Received filter create request: Model [model]([id]) stored from tenant: [identity zone id]` 
        -   `Received filter create request: Model [model]([id]) deactivated.[odm type] version [odm version] from tenant: [identity zone id]` 


-   Tenant and service instance lifecycle
    -   Tenant deletion flag
        -   `Enable tenant deletion flag explicitly set to [new value] during update of the service instance [service instance id] by [user]` 
        -   `Value of enable tenant deletion flag removed (old value: [old value]) during update of the service instance [service instance id] by [user]` 
        -   `Enable tenant deletion flag changed from [old value] to [new value] during update of the service instance [service instance id] by [user]` 

    -   Subscription
        -   `Received subscription onboarding callback from identity zone: [identity zone] and subdomain: [subdomain] to service instance: [service instance]` 
        -   `Successfully processed subscription onboarding callback from identity zone: [identity zone] and subdomain: [subdomain] to service instance: [service instance]` 
        -   `Received subscription offboarding callback from identity zone: [identity zone] and subdomain: [subdomain] to service instance: [service instance]` 
        -   `Successfully processed subscription offboarding callback from identity zone: [identity zone] and subdomain: [subdomain] to service instance: [service instance]` 

    -   Operations on service instances
        -   `[operation] failed for service instance: [service instance] with error: [error message]` 
        -   `Provisioning service instance: [service instance] for identity zone: [identity zone] and subdomain: [subdomain]` 
        -   `Successfully provisioned service instance: [service instance] for identity zone: [identity zone] and subdomain: [subdomain]` 
        -   `Updating service instance: [service instance] for identity zone: [identity zone] and subdomain: [subdomain] with provided configuration: [configuration]` 
        -   `Enable tenant deletion flag not explicitly set to true during deletion of the last service instance [service instance] by [user]` 
            -   The deletion of the last service instance implies the deletion of the tenant. This flag is supposed to catch accidents.

        -   `Deprovisioning service instance: [service instance] for identity zone: [identity zone]` 
        -   `Deprovisioning service instance: [service instance] for identity zone: [identity zone] and subdomain: [subdomain]` 
        -   `Successfully deprovisioned service instance: [service instance] for identity zone: [identity zone]` 
        -   `Successfully deprovisioned service instance: [service instance] for identity zone: [identity zone] and subdomain: [subdomain]` 



