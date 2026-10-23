<!-- loio2b6b9a66c8fb40a6ac561574b1d820f3 -->

# Protecting Your Credentials

These recommendations help you evaluate the security of the configuration of SAP Master Data Integration in your landscape.

> ### Remember:  
> As part of the [cloud shared responsibility model](https://www.sap.com/documents/2024/09/fe27cbd9-d87e-0010-bca6-c68f7e60039b.html), you are responsible for determining if any of these recommendations are relevant to your environment and to what extent.
> 
> The security recommendations are provided as a courtesy, without a warranty, and may be subject to change. For more information, see the [disclaimer](https://help.sap.com/docs/disclaimer).

Credentials used by clients may allow read- and write-access to the master data of your company. Make sure they are always stored and transmitted securely.

Credentials that have been stored or transmitted insecurely must be rotated. See the section about [Rotating leaked credentials](protecting-your-credentials-2b6b9a6.md#loio2b6b9a66c8fb40a6ac561574b1d820f3__rotating-leaked-credentials) for instructions on how to do this.



<a name="loio2b6b9a66c8fb40a6ac561574b1d820f3__always-use-https"/>

## Always Use HTTPS

Ensure that HTTPS is used in every communication with SAP Master Data Integration service and SAP Authorization and Trust Management service \(XSUAA\).

Pay attention not only to the configuration of the integration in the client applications and in the Destination Service, but also to requests sent manually in order to debug the integration.

If HTTP is used in any request, even if in a request that returned an error, these credentials may have been transmitted insecurely on the network and should be considered leaked.

In case that happens, follow the steps in the [Rotating leaked credentials](protecting-your-credentials-2b6b9a6.md#loio2b6b9a66c8fb40a6ac561574b1d820f3__rotating-leaked-credentials) section.



<a name="loio2b6b9a66c8fb40a6ac561574b1d820f3__enforce-validation-of-https-certificates-in-the-clients"/>

## Enforce Validation of HTTPS Certificates in the Clients

If your client application allows choosing to validate the certificates used in the HTTPS connection, make sure that it does validate them.

Disabling such validation allows attackers to impersonate SAP Master Data Integration service or SAP Authorization and Trust Management service \(XSUAA\), capture the used credentials or spy on the traffic between the client application and SAP Master Data Integration.

If for any reason HTTPS certificates are not validated in some request, follow the steps in the [Rotating leaked credentials](protecting-your-credentials-2b6b9a6.md#loio2b6b9a66c8fb40a6ac561574b1d820f3__rotating-leaked-credentials) section.



<a name="loio2b6b9a66c8fb40a6ac561574b1d820f3__rotating-leaked-credentials"/>

## Rotating Leaked Credentials

If the protection mechanisms are not present in a request, the credentials used in this request may have been leaked and should be treated as such. The same applies when credentials have been stored insecurely.

Delete the service key corresponding to the leaked credentials from your service instance to ensure that they are invalidated. Create a new service key to replace the leaked one, and configure the respective client with the newly generated credentials.



<a name="loio2b6b9a66c8fb40a6ac561574b1d820f3__related-links"/>

## Related Links

-   [Connecting Applications via Service Instances](../initial-setup-and-administration/connecting-applications-via-service-instances-e01bb46.md) 
-   [Disconnecting Aplications](../initial-setup-and-administration/disconnecting-applications-d09d7b9.md) 

