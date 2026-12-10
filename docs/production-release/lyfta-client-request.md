# Request for a Lyfta REST OAuth client

Hello Lyfta team,

LifeOS is a personal application at `https://lifeos.co.nz`. Its owner would like to connect their own Lyfta account to import workout history and training progress. The integration uses the documented Lyfta REST API and will only request the `training:read` scope.

Please confirm whether you can issue LifeOS a REST OAuth client for the authorization code flow with PKCE S256. The exact redirect URI is:

`https://api.lifeos.co.nz/api/v1/integrations/lyfta/oauth/callback`

Could you confirm the registration process, any prerequisites or callback restrictions, and the supported token endpoint authentication method? LifeOS can keep a confidential client secret on its backend if required. Please also confirm access-token lifetime, refresh-token rotation, and the steps an owner uses to revoke access.

Thank you.
