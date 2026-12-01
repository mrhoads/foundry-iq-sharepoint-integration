# SharePoint Online + Azure AI Search setup guide

Infrastructure and a manual integration walkthrough based on Microsoft's
[SharePoint Online indexer guide](https://learn.microsoft.com/en-us/azure/search/search-how-to-index-sharepoint-online).

This environment-neutral version of the README uses placeholders instead of
deployment-specific identifiers and names. Replace every `<placeholder>`,
including its angle brackets, with your organization's values before running
commands or submitting requests. Do not put credentials or access tokens in
this document.

The infrastructure and Search commands require the companion `infra/` and
`requests/` directories from this sample. Run commands from their parent directory.
The deployment commands below explicitly override the template's default names;
do not omit those parameters when deploying into another environment.

## Azure resources

Deploy all resources in `<azure-region>`, in resource group `<resource-group-name>`.
Choose a region that supports the required Search and Foundry resources.

| Resource | Name | Configuration |
| --- | --- | --- |
| Azure AI Search | `<search-service-name>` | Standard S1, one replica, one partition |
| User-assigned managed identity | `<managed-identity-name>` | Attached to Search |
| Microsoft Foundry resource | `<foundry-account-name>` | AIServices S0, project management enabled |
| Foundry project | `<foundry-project-name>` | Project under the new Foundry resource |

Search endpoint: `https://<search-service-name>.search.windows.net`

Foundry project endpoint:
`https://<foundry-account-name>.services.ai.azure.com/api/projects/<foundry-project-name>`

Record the Search identity's `<managed-identity-client-id>` and
`<managed-identity-principal-id>` from your deployment. Its principal ID is also
called its object ID. These IDs are different and are not interchangeable.

Both services use Entra authentication only: API-key authentication is disabled.
Public endpoints are enabled for this demo; this is not a private-network design.
One Search replica minimizes cost but is not a production high-availability
configuration. Search incurs ongoing charges even when idle. Semantic ranker,
model deployments, agents, AI enrichment, and vectorization are not enabled.
The Foundry project is provisioned separately: it is not automatically connected
to Search and does not automatically ingest SharePoint content.

## Reproduce the infrastructure

Requires Azure CLI, Bicep, and permissions to create resource groups and resources.
Choose your intended subscription explicitly. Use globally unique names for the
Search service and Foundry account/custom subdomain.

**Bash**

```bash
SUBSCRIPTION_ID="<subscription-id>"
LOCATION="<azure-region>"
RG="<resource-group-name>"
SEARCH="<search-service-name>"
IDENTITY="<managed-identity-name>"
FOUNDRY_ACCOUNT="<foundry-account-name>"
FOUNDRY_PROJECT="<foundry-project-name>"
DEPLOYMENT_NAME="<deployment-name>"

DEPLOYMENT_PARAMETERS=(
  "location=$LOCATION"
  "resourceGroupName=$RG"
  "searchServiceName=$SEARCH"
  "searchIdentityName=$IDENTITY"
  "foundryAccountName=$FOUNDRY_ACCOUNT"
  "foundryProjectName=$FOUNDRY_PROJECT"
)

az login
az account set --subscription "$SUBSCRIPTION_ID"
az deployment sub validate \
  --subscription "$SUBSCRIPTION_ID" --location "$LOCATION" \
  --template-file infra/main.bicep \
  --parameters "${DEPLOYMENT_PARAMETERS[@]}"
az deployment sub what-if \
  --subscription "$SUBSCRIPTION_ID" --location "$LOCATION" \
  --template-file infra/main.bicep \
  --parameters "${DEPLOYMENT_PARAMETERS[@]}"
az deployment sub create \
  --subscription "$SUBSCRIPTION_ID" --location "$LOCATION" \
  --name "$DEPLOYMENT_NAME" --template-file infra/main.bicep \
  --parameters "${DEPLOYMENT_PARAMETERS[@]}"
```

**PowerShell 7+ (Windows equivalent)**

```powershell
$SUBSCRIPTION_ID = "<subscription-id>"
$LOCATION = "<azure-region>"
$RG = "<resource-group-name>"
$SEARCH = "<search-service-name>"
$IDENTITY = "<managed-identity-name>"
$FOUNDRY_ACCOUNT = "<foundry-account-name>"
$FOUNDRY_PROJECT = "<foundry-project-name>"
$DEPLOYMENT_NAME = "<deployment-name>"

$DeploymentArguments = @(
  "--subscription", $SUBSCRIPTION_ID,
  "--location", $LOCATION,
  "--template-file", "infra/main.bicep",
  "--parameters",
  "location=$LOCATION",
  "resourceGroupName=$RG",
  "searchServiceName=$SEARCH",
  "searchIdentityName=$IDENTITY",
  "foundryAccountName=$FOUNDRY_ACCOUNT",
  "foundryProjectName=$FOUNDRY_PROJECT"
)

az login
az account set --subscription $SUBSCRIPTION_ID
az deployment sub validate @DeploymentArguments
az deployment sub what-if @DeploymentArguments
az deployment sub create --name $DEPLOYMENT_NAME @DeploymentArguments
```

In either shell, review validation and what-if results before executing the create
command. This template deploys infrastructure only, not the indexer, Entra
ingestion app, or permissions.

## Configure the SharePoint integration

### 1. Confirm prerequisites and boundaries

1. Obtain the SharePoint site home URL:
   `https://<sharepoint-hostname>/sites/<site-name>`. Do not use a document URL,
   sharing link, or `Forms/AllItems.aspx` library view. Preserve `/teams/` instead
   of `/sites/` if that is the site's actual path.
2. Obtain `<sharepoint-tenant-id>`, the Directory (tenant) ID of the tenant that
   owns the SharePoint site. The simple federation steps below assume the app,
   managed identity, and SharePoint site are in that same tenant. If not, stop
   and follow the source article's cross-tenant instructions; do not substitute
   the Azure tenant for the SharePoint tenant.
3. Arrange an Entra administrator who can grant application consent and, if
   needed, a SharePoint administrator who can grant access to specific sites.


### 2. Grant your operator access to Search

In the Search resource's **Access control (IAM)**, an authorized administrator
should grant the person running these requests:

- **Search Service Contributor** to create/manage the data source, index, and indexer.
- **Search Index Data Reader** to run the example search query.

Scope both roles to this Search service. Subscription Owner alone does not grant
these data-plane permissions. These are roles for the **operator**, not the Search
managed identity. Allow several minutes for propagation.

In a terminal at the sample's root directory:

**Bash**

```bash
SUBSCRIPTION_ID="<subscription-id>"
RG="<resource-group-name>"
SEARCH="<search-service-name>"
IDENTITY="<managed-identity-name>"
SEARCH_ENDPOINT="https://${SEARCH}.search.windows.net"
SEARCH_API_VERSION="2026-08-01-preview"

az login
az account set --subscription "$SUBSCRIPTION_ID"
az account show --subscription "$SUBSCRIPTION_ID" \
  --query '{subscription:name,tenant:tenantId}' -o json
az identity show --subscription "$SUBSCRIPTION_ID" \
  --resource-group "$RG" --name "$IDENTITY" \
  --query '{resourceId:id,clientId:clientId,principalId:principalId}' -o json
```

**PowerShell 7+ (Windows equivalent)**

```powershell
$SUBSCRIPTION_ID = "<subscription-id>"
$RG = "<resource-group-name>"
$SEARCH = "<search-service-name>"
$IDENTITY = "<managed-identity-name>"
$SEARCH_ENDPOINT = "https://${SEARCH}.search.windows.net"
$SEARCH_API_VERSION = "2026-08-01-preview"

az login
az account set --subscription $SUBSCRIPTION_ID
az account show --subscription $SUBSCRIPTION_ID --query '{subscription:name,tenant:tenantId}' -o json
az identity show --subscription $SUBSCRIPTION_ID --resource-group $RG --name $IDENTITY --query '{resourceId:id,clientId:clientId,principalId:principalId}' -o json
```

Record the identity's resource ID, client ID, and principal ID. These values are
identifiers, not credentials. The preview API version above is the version used
by the source article when this walkthrough was prepared; confirm it remains
supported before use.

### 3. Register an Entra ingestion app and grant consent

**`Sites.Selected` enables selective access; it does not select any sites.**
Microsoft's [Grant site access when using Sites.Selected](https://learn.microsoft.com/en-us/azure/search/search-how-to-index-sharepoint-online#grant-site-access-when-using-sitesselected)
documentation requires **both Entra admin consent and a separate SharePoint
permission assignment on each target site**, before running the indexer:

| Action | Where it happens | What it authorizes |
| --- | --- | --- |
| Add the `Sites.Selected` application permission | Entra app registration | Declares the permission the app requests; adding it alone grants no access. |
| Grant admin consent for `Sites.Selected` | Microsoft Entra ID | Allows the app to use scoped SharePoint permissions, but grants access to **no sites** by itself. |
| Assign the app a `read` role on a target site | SharePoint, through Microsoft Graph or PnP PowerShell | Grants read access to **that site**. Repeat for each approved site. |

These are separate authorization decisions, not duplicate grants. Entra consent
approves the permission model for the app; the site assignment specifies **which
site** and **what level of access**. For example, with only `Sites.Selected`
consented, the app cannot read any site. After a `read` grant on Site A, it can read
Site A but not ungranted Site B. This assumes no other, broader permissions have
been granted; see the additive-permissions explanation below.

Putting a site URL in the Search data source **does not grant access**. With this
permission model, the indexer fails for a target site without an explicit site
grant. The steps below first establish Entra consent (parts 3-4), then the
SharePoint site grant (part 5). Microsoft Graph PowerShell, Graph Explorer, curl,
and PnP are alternative ways to perform **part 5**, not alternatives to Entra
consent.

For the underlying authorization model, see Microsoft's
[How Selected scopes work with SharePoint and OneDrive permissions](https://learn.microsoft.com/en-us/graph/permissions-selected-overview#how-selected-scopes-work-with-sharepoint-and-onedrive-permissions).
The app must also authenticate with a valid token containing the consented
permission; Step 4 below configures the secretless authentication trust.

1. In **Microsoft Entra ID > App registrations > New registration**, create
   `<ingestion-app-name>` for this organization only. No redirect URI is needed
   for this application-only authentication path.
2. Record its **Application (client) ID** as `<ingestion-app-client-id>` and its
   **Directory (tenant) ID**.
3. Under **API permissions > Add a permission > Microsoft Graph >
   Application permissions**, select **Sites.Selected** for site-restricted
   access. Follow the Search indexer guide's
   [Grant site access when using Sites.Selected](https://learn.microsoft.com/en-us/azure/search/search-how-to-index-sharepoint-online#grant-site-access-when-using-sitesselected)
   instructions and Microsoft's
   [Selected permissions overview](https://learn.microsoft.com/en-us/graph/permissions-selected-overview).
4. Have an authorized administrator select **Grant admin consent** for
   `Sites.Selected`. Consent alone grants access to **no sites**; each site needs
   a separate permission assignment.
5. Have an authorized administrator grant the ingestion app **read** access on
   each approved site. **Choose ONE method per site. These are alternatives,
   not sequential steps.**
   - [Option A: Microsoft Graph PowerShell](#option-a-grant-a-site-permission-with-microsoft-graph-powershell)
     **(preferred)**: use Microsoft's built-in client with interactive sign-in.
     No new app registration, client secret, or manual token copying is needed.
   - [Option B: Graph Explorer](#option-b-grant-a-site-permission-with-graph-explorer):
     perform the same grant in the browser.
   - [Option C: curl](#option-c-grant-a-site-permission-with-curl): perform the
     same request using an admin Graph token you already obtained.
   - Alternatively, use PnP PowerShell: `Grant-PnPEntraIDAppSitePermission -AppId
     "<ingestion-app-client-id>" -DisplayName "<ingestion-app-name>"
     -Site "https://<sharepoint-hostname>/sites/<site-name>" -Permissions Read`.
     The linked Search guide includes this example.
6. Confirm the app has no tenant-wide read grants such as `Files.Read.All` or
   `Sites.Read.All`. Permissions are additive: adding `Sites.Selected` does
   **not** restrict an existing broad grant. See the
   [practical examples](#what-permissions-are-additive-means) below. If broad
   permissions were previously consented, have an administrator revoke those
   grants as well.

The site grant targets the **ingestion app registration**, not your operator
account or the Search managed identity. An app with `Sites.Selected` cannot
index an ungranted site, even if its URL is added to the Search data source.
The administrator performing the site grant needs separate permission to manage
site permissions; do not grant the ingestion app tenant-wide management access
just to let it grant itself access.

These steps cover document-library indexing **without ACL ingestion**, as used
in this walkthrough. The source article also documents tenant-wide indexing with
`Files.Read.All` and `Sites.Read.All`; that is a different permission model, not
an additional requirement for the site-restricted path. For ACL ingestion or
SharePoint group resolution, follow the separate
[permissions-by-ACL-scenario matrix](https://learn.microsoft.com/en-us/azure/search/search-indexer-sharepoint-access-control-lists#permissions-by-acl-scenario),
including its API-surface and site-role requirements; do not assume the same
Graph-only `read` setup is sufficient.

For the **ingestion app**, use **Application**, not Delegated, permissions. Do not
create a client secret, enable public client flows, or configure device-code login
for this secretless application-only walkthrough. The administrative clients
below are separate: they can use delegated permissions to manage the site grants.

**The choice below applies only to the SharePoint site-permission grant.** After
completing your chosen method, perform the permission review in part 6 above and
continue with **Step 4: Trust the Search managed identity**. The later Search
data-source, index, and indexer configuration steps are still required.

#### Option A: Grant a site permission with Microsoft Graph PowerShell

**Preferred on macOS, Linux, and Windows with PowerShell 7+.** This method uses
Microsoft Graph PowerShell's built-in client. It obtains and attaches the access
token automatically; you do not create another app registration, supply a client
ID or secret for sign-in, or copy a bearer token.

Your organization must permit this client, and an authorized administrator must
approve consent to its delegated **`Sites.FullControl.All`** permission. Sign in
as a **SharePoint Administrator who is also a member of the target site**.
Azure subscription Owner alone is insufficient. This broad permission belongs
to the administrative client, **not the ingestion app**, which keeps its
`Sites.Selected` application permission.

Use this method only if the intended site grant has not already been completed
through another method. The commands below use single-line requests and JSON
to avoid multiline hashtable and backtick paste errors.

**1. Open PowerShell 7 and install the authentication module once.**

If currently in Bash, start PowerShell with:

```bash
pwsh
```

In PowerShell, install the module if it is not already available:

```powershell
Install-Module Microsoft.Graph.Authentication -Scope CurrentUser;
```

**2. Set the site inputs and connect.** Replace the placeholders; preserve
`/teams/` instead of `/sites/` if that is the site's actual path.

```powershell
$TenantId = "<sharepoint-tenant-id>";
$SharePointHost = "<sharepoint-hostname>";
$SitePath = "/sites/<site-name>";
Connect-MgGraph -TenantId $TenantId -Scopes "Sites.FullControl.All" -ContextScope Process;
```

Complete the browser sign-in and any required administrator consent. This
Graph sign-in is separate from the Azure CLI session; your existing `az login`
does not supply this client's Graph permissions.

**3. Resolve the site and review existing grants.**

```powershell
$Site = Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/sites/${SharePointHost}:${SitePath}";
$SiteId = $Site.id;
$Site | ConvertTo-Json -Depth 5;
```

Confirm that the returned `webUrl` is the approved site. Then list its grants:

```powershell
$PermissionsUri = "https://graph.microsoft.com/v1.0/sites/$SiteId/permissions";
Invoke-MgGraphRequest -Method GET -Uri $PermissionsUri | ConvertTo-Json -Depth 10;
```

If the intended ingestion app already has the required `read` grant, skip the
POST in part 4. Follow any `@odata.nextLink` returned by the list request to
review additional pages.

**4. Grant the ingestion app read access.** In the single-line JSON below, replace
`<ingestion-app-client-id>` with the ingestion app's **Application (client) ID**,
not the managed identity's ID. Replace `<ingestion-app-name>` with its display
name; JSON-escape any quotes or backslashes in that name.

```powershell
$Body = '{"roles":["read"],"grantedToIdentities":[{"application":{"id":"<ingestion-app-client-id>","displayName":"<ingestion-app-name>"}}]}';
$Grant = Invoke-MgGraphRequest -Method POST -Uri $PermissionsUri -ContentType "application/json" -Body $Body;
$Grant | ConvertTo-Json -Depth 10;
```

**The POST above changes the site's permissions.** It grants the ingestion app
`read` access to the site identified by `$SiteId`, not tenant-wide access.
Success is **HTTP 201 Created** with a permission object. Confirm the returned
`roles` contains `read`, the application ID matches the intended ingestion app,
and a permission `id` is present. Save that permission ID for review or revocation.
Repeat the lookup, review, and grant only for each additional approved site.

**5. Disconnect when finished.**

```powershell
Disconnect-MgGraph;
```


**Option A is complete. Skip Options B and C**, review part 6 above, and continue
with [Step 4: Trust the Search managed identity](#4-trust-the-search-managed-identity-from-the-ingestion-app).
The ingestion app still needs its separate `Sites.Selected` admin consent and
the federation configuration; this site grant replaces neither.

See Microsoft's [Graph PowerShell authentication instructions](https://learn.microsoft.com/en-us/powershell/microsoftgraph/authentication-commands),
[`Invoke-MgGraphRequest` reference](https://learn.microsoft.com/en-us/powershell/module/microsoft.graph.authentication/invoke-mggraphrequest),
and [create-site-permission API requirements](https://learn.microsoft.com/en-us/graph/api/site-post-permissions?view=graph-rest-1.0).

#### Option B: Grant a site permission with Graph Explorer

**Use this alternative only if you did not complete Option A, Option C, or a
PnP site grant.**

This browser-based alternative uses Microsoft's existing Graph Explorer client.
You do not need to register a separate admin app, change the ingestion app's
authentication settings, or copy a bearer token into your terminal. Your
organization must permit Graph Explorer, and administrator consent may still
be required for its permissions.

1. Open [Graph Explorer](https://developer.microsoft.com/graph/graph-explorer/)
   and sign in to the tenant that owns the site. Use a **SharePoint Administrator
   who is also a member of the target site**; Azure subscription Owner alone is
   insufficient.
2. Use **Modify permissions**, or the profile menu's **Consent to permissions**,
   to request Microsoft Graph delegated **Sites.FullControl.All**. Have an
   authorized administrator approve consent if required. This permission belongs
   to the **Graph Explorer client**, not `<ingestion-app-name>`.
3. Select **GET**, API version **v1.0**, and run the following request after
   replacing the hostname and site path placeholders:

   ```http
   https://graph.microsoft.com/v1.0/sites/<sharepoint-hostname>:/sites/<site-name>?$select=id,webUrl
   ```

4. Copy the complete response `id`, including the hostname and both
   comma-separated GUIDs. Select **POST**, retain **v1.0**, and set the request URL
   to:

   ```http
   https://graph.microsoft.com/v1.0/sites/<complete-site-id>/permissions
   ```

5. In **Request body**, enter the following JSON, replacing
   `<ingestion-app-client-id>` with the ingestion app's **Application (client)
   ID**, not the managed identity's ID. Replace `<ingestion-app-name>` with the
   app's display name. Select **Run query** to create the grant:

   ```json
   {
     "roles": ["read"],
     "grantedToIdentities": [
       {
         "application": {
           "id": "<ingestion-app-client-id>",
           "displayName": "<ingestion-app-name>"
         }
       }
     ]
   }
   ```

Expect **HTTP 201 Created** and a permission object. Save its permission `id` for
review or revocation, and repeat for each approved site. Graph Explorer supplies
the authorization header automatically. This POST changes live site permissions;
it is an alternative to the PowerShell/curl/PnP grant, not an additional grant to run.
The ingestion app still needs its own `Sites.Selected` admin consent from part 4
above; Graph Explorer consent does not replace that consent.

**Option B is complete. Skip Option C**, review part 6 above, and continue with
[Step 4: Trust the Search managed identity](#4-trust-the-search-managed-identity-from-the-ingestion-app).

See Microsoft's [Graph Explorer usage and consent instructions](https://learn.microsoft.com/en-us/graph/graph-explorer/graph-explorer-overview)
and [create-site-permission API requirements](https://learn.microsoft.com/en-us/graph/api/site-post-permissions?view=graph-rest-1.0).

#### Option C: Grant a site permission with curl

**Use this option only if you did not grant the site permission with Option A,
Option B, or PnP PowerShell.** It creates the same site grant, not an additional
permission.

Run these commands as a **separate administrative operation**, not as the
ingestion app. They change SharePoint permissions; they are not needed just to
create the Azure resources.

The [Graph create-site-permission API](https://learn.microsoft.com/en-us/graph/api/site-post-permissions?view=graph-rest-1.0)
requires a **Microsoft Graph access token with `Sites.FullControl.All`**, not a
Search token or a token with only `Sites.Selected`. For delegated authentication,
the signed-in user must also have an administrator role such as **SharePoint
Administrator** and be a member of the target site. Azure subscription Owner is
not sufficient. Use an organization-approved admin Graph client to obtain this
short-lived token; do not grant the ingestion app `Sites.FullControl.All`.

Choose the **Bash** or **PowerShell** implementation below, not both.

**Bash**

In Bash, read the token without echoing it or putting its value in shell history.
Do not paste tokens into this document, commit them, or enable shell tracing:

```bash
printf 'Paste the short-lived admin Microsoft Graph token: '
read -r -s GRAPH_ADMIN_TOKEN
printf '\n'
```

First, [resolve the site ID from its URL](https://learn.microsoft.com/en-us/graph/api/site-getbypath?view=graph-rest-1.0).
For a site at `https://<sharepoint-hostname>/sites/<site-name>`, replace the
hostname/path placeholders below and run:

```bash
SHAREPOINT_HOST="<sharepoint-hostname>"
SITE_PATH="/sites/<site-name>"

curl --fail-with-body --silent --show-error \
  --request GET \
  --url "https://graph.microsoft.com/v1.0/sites/${SHAREPOINT_HOST}:${SITE_PATH}?\$select=id,webUrl" \
  --header "Authorization: Bearer ${GRAPH_ADMIN_TOKEN}"
```

`SHAREPOINT_HOST` is only the hostname, without `https://` or a path.
`SITE_PATH` is the site's actual path, starting with `/sites/` or `/teams/`.

Copy the response's complete `id`, including its hostname and both comma-separated
GUIDs, into `SITE_ID`. Set `INGESTION_APP_CLIENT_ID` to the **Application (client)
ID of `<ingestion-app-name>`**, not its object ID and not the managed identity's
client/principal ID. Then issue the POST:

```bash
SITE_ID="<hostname,site-collection-guid,site-guid>"
INGESTION_APP_CLIENT_ID="<ingestion-app-client-id>"
INGESTION_APP_NAME="<ingestion-app-name>"

curl --fail-with-body --silent --show-error \
  --request POST \
  --url "https://graph.microsoft.com/v1.0/sites/${SITE_ID}/permissions" \
  --header "Authorization: Bearer ${GRAPH_ADMIN_TOKEN}" \
  --header "Content-Type: application/json" \
  --write-out '\nHTTP %{http_code}\n' \
  --data-binary @- <<JSON
{
  "roles": ["read"],
  "grantedToIdentities": [
    {
      "application": {
        "id": "${INGESTION_APP_CLIENT_ID}",
        "displayName": "${INGESTION_APP_NAME}"
      }
    }
  ]
}
JSON

unset GRAPH_ADMIN_TOKEN
```

Use an app display name without JSON-special characters in this shell example,
or JSON-escape the name before including it in the request body.

**PowerShell 7+ (Windows equivalent)**

This implements the same lookup and grant without curl or Bash-specific input
syntax. Enter the token only at the hidden prompt; do not paste it into a command
or save it in this document. Do not enable HTTP debugging or tracing that logs
authorization headers.

First, resolve the site ID:

```powershell
$GraphAdminToken = Read-Host "Paste the short-lived admin Microsoft Graph token" -AsSecureString
$SharePointHost = "<sharepoint-hostname>"
$SitePath = "/sites/<site-name>"
$LookupUri = "https://graph.microsoft.com/v1.0/sites/${SharePointHost}:${SitePath}?`$select=id,webUrl"

$Site = Invoke-RestMethod -Method Get -Uri $LookupUri -Authentication Bearer -Token $GraphAdminToken
$Site | Select-Object id, webUrl
```

Confirm that `webUrl` identifies the approved site before running the POST:

```powershell
$IngestionAppClientId = "<ingestion-app-client-id>"
$IngestionAppName = "<ingestion-app-name>"
$GrantBody = @{
  roles = @("read")
  grantedToIdentities = @(
    @{
      application = @{
        id = $IngestionAppClientId
        displayName = $IngestionAppName
      }
    }
  )
} | ConvertTo-Json -Depth 5

try {
  $Permission = Invoke-RestMethod -Method Post -Uri "https://graph.microsoft.com/v1.0/sites/$($Site.id)/permissions" -Authentication Bearer -Token $GraphAdminToken -ContentType "application/json" -Body $GrantBody -StatusCodeVariable GrantStatus
  "HTTP $GrantStatus"
  $Permission
}
finally {
  $GraphAdminToken.Dispose()
  Remove-Variable GraphAdminToken
}
```

If you stop after the lookup without executing the POST block, dispose of the token
with `$GraphAdminToken.Dispose(); Remove-Variable GraphAdminToken`.

Success is **HTTP 201 Created** with a permission object. Record its permission
`id` for later review or revocation. Repeat for each approved site, using a fresh
admin token if necessary. This POST grants only that site's `read` role to the
ingestion app; it does not grant tenant-wide access or change your Search roles.
The app must also have the `Sites.Selected` admin consent from part 4 above.

#### What "permissions are additive" means

An app can use **any applicable granted permission**. Adding a narrower
permission does not subtract access granted by a broader permission;
`Sites.Selected` is not a deny rule or a cap on the app's other permissions.

| Consented application permissions and site grants | Effective access |
| --- | --- |
| `Sites.Selected`, no site grants | No site access through `Sites.Selected` |
| `Sites.Selected`, `read` grant on Site A | Read access to Site A, not ungranted Site B |
| `Sites.Selected` plus `Sites.Read.All`, `read` grant on Site A | Tenant-wide site read access remains; Site B is not blocked |
| `Sites.Selected` plus `Files.Read.All`, `read` grant on Site A | Tenant-wide file read access remains; files outside Site A are not blocked |

For example, if you first consented to `Sites.Read.All`, then added
`Sites.Selected` and granted Site A, you have **not** restricted the app to Site A.
An authorized administrator must revoke the existing tenant-wide consented
app-role grants on the ingestion app's service principal (Enterprise
application). Merely editing the app registration's requested-permissions list
is not proof that existing consented grants are gone. Review any other broad
grants, including write/full-control permissions and any SharePoint API grants.

After revocation and propagation, verify with a **fresh ingestion-app token**
that Site A is readable and Site B is denied. Previously issued access tokens can
remain valid until they expire. Keep the administrative grant-management token
out of this test: its broad permissions would not demonstrate the ingestion
app's actual access. Setting the Search data source to Site A alone is also not a
security restriction on the app's underlying SharePoint permissions.

### 4. Trust the Search managed identity from the ingestion app

In the ingestion app registration:

1. Open **Certificates & secrets > Federated credentials > Add a credential**.
2. Select the **Managed Identity** scenario.
3. Select your subscription, resource group `<resource-group-name>`, and identity
   `<managed-identity-name>`.
4. Name the credential `<federated-credential-name>` and save.

For manual credential configuration, the issuer is
`https://login.microsoftonline.com/<sharepoint-tenant-id>/v2.0`, the subject is
`<managed-identity-principal-id>` (the managed identity's **principal/object ID**),
and the audience is `api://AzureADTokenExchange`. These instructions assume the
same-tenant setup described above.
Prefer the portal's managed-identity picker to avoid mixing up identifiers.
See Microsoft's [managed-identity federation instructions](https://learn.microsoft.com/en-us/entra/workload-id/workload-identity-federation-config-app-trust-managed-identity)
for the credential fields and supported scenarios.

Attaching the UAMI to Search alone does not grant SharePoint access. The ingestion
app's consented permissions plus this trust relationship are both required.

### 5. Create the data source

Copy the example so local settings stay out of version control:

**Bash**

```bash
cp requests/sharepoint-datasource.example.json requests/sharepoint-datasource.local.json
```

**PowerShell 7+ (Windows equivalent)**

```powershell
Copy-Item requests/sharepoint-datasource.example.json requests/sharepoint-datasource.local.json
```

Edit **`requests/sharepoint-datasource.local.json`**, not the example file.
Replace all five placeholders, including the surrounding `<` and `>` characters.
Do not change the connection-string field names or its semicolon separators.

| Placeholder | Value to enter |
| --- | --- |
| `<sharepoint-site-url>` | The full HTTPS URL of the **site itself**: `https://<sharepoint-hostname>/sites/<site-name>`, or its actual `/teams/` equivalent. |
| `<ingestion-app-client-id>` | The **Application (client) ID** of `<ingestion-app-name>`. Do not use an admin client or managed identity ID. |
| `<sharepoint-tenant-id>` | The **Directory (tenant) ID of the tenant that owns the SharePoint site**. Confirm that it is also the app and managed identity tenant for this same-tenant walkthrough. |
| `<managed-identity-client-id>` | The **client ID** of `<managed-identity-name>`. Do not use its principal/object ID or the ingestion app's client ID. |
| `<managed-identity-resource-id>` | The full ARM resource ID returned by `az identity show`: `/subscriptions/<subscription-id>/resourceGroups/<resource-group-name>/providers/Microsoft.ManagedIdentity/userAssignedIdentities/<managed-identity-name>`. |

Obtain IDs from your own app registration and managed identity. Obtain the
SharePoint site URL from the site itself or the Graph site lookup.

**What `<sharepoint-site-url>` should look like**

Use the site's base URL, including `https://`, the SharePoint hostname, and its
actual site path. Both `/sites/` and `/teams/` paths are valid; preserve whichever
your site uses:

```text
https://<sharepoint-hostname>/sites/<site-name>
https://<sharepoint-hostname>/teams/<site-name>
```

For example, `<sharepoint-hostname>` has the form `<tenant-name>.sharepoint.com`
in the commercial Microsoft 365 cloud. Use your actual hostname, not a tenant GUID.

Open the site's home page to identify the site, or use the `webUrl` returned by
the Graph site-lookup request in part 5 of Step 3. Use **the same site on which
you granted the ingestion app read access**. Do not enter the Graph comma-separated
site ID, a sharing link, a document/library URL, or a page URL:

| If the browser URL is... | Enter this site URL instead |
| --- | --- |
| `https://<sharepoint-hostname>/sites/<site-name>/Shared%20Documents/Forms/AllItems.aspx?...` | `https://<sharepoint-hostname>/sites/<site-name>` |
| `https://<sharepoint-hostname>/sites/<site-name>/SitePages/Home.aspx` | `https://<sharepoint-hostname>/sites/<site-name>` |

The connection string starts with
`SharePointOnlineEndpoint=<sharepoint-site-url>;ApplicationId=<ingestion-app-client-id>;...`.
Do not include the document library name, `/SitePages/Home.aspx`, query string,
or fragment in the site URL. Keep `container.name` as `defaultSiteLibrary` to
index that site's default document library; selecting a different library needs
different container configuration.

The connection string's `ApplicationId` and `FederatedCredentialApplicationId`
are intentionally different values. The latter is the UAMI's own client ID for
this same-tenant setup. Keep the explicit `identity` block so the indexer uses
the user-assigned identity rather than falling back to a system-assigned identity.

**Bash**

```bash
az rest --method put --resource https://search.azure.com \
  --url "${SEARCH_ENDPOINT}/datasources/sharepoint-datasource?api-version=${SEARCH_API_VERSION}" \
  --body @requests/sharepoint-datasource.local.json
```

**PowerShell 7+ (Windows equivalent)**

```powershell
az rest --method put --resource https://search.azure.com --url "${SEARCH_ENDPOINT}/datasources/sharepoint-datasource?api-version=${SEARCH_API_VERSION}" --body '@requests/sharepoint-datasource.local.json'
```

`az rest` obtains a short-lived Entra token; no API key or saved bearer token is
needed. Use an Azure login for the Search tenant.

### 6. Create the index

**Bash**

```bash
az rest --method put --resource https://search.azure.com \
  --url "${SEARCH_ENDPOINT}/indexes/sharepoint-index?api-version=${SEARCH_API_VERSION}" \
  --body @requests/sharepoint-index.json
```

**PowerShell 7+ (Windows equivalent)**

```powershell
az rest --method put --resource https://search.azure.com --url "${SEARCH_ENDPOINT}/indexes/sharepoint-index?api-version=${SEARCH_API_VERSION}" --body '@requests/sharepoint-index.json'
```

The index contains document text and source metadata for keyword search. It has
no vectors, embeddings, semantic configuration, or document-security fields.

### 7. Create the indexer

**Bash**

```bash
az rest --method put --resource https://search.azure.com \
  --url "${SEARCH_ENDPOINT}/indexers/sharepoint-indexer?api-version=${SEARCH_API_VERSION}" \
  --body @requests/sharepoint-indexer.json
```

**PowerShell 7+ (Windows equivalent)**

```powershell
az rest --method put --resource https://search.azure.com --url "${SEARCH_ENDPOINT}/indexers/sharepoint-indexer?api-version=${SEARCH_API_VERSION}" --body '@requests/sharepoint-indexer.json'
```

Creation starts an initial indexing run. Subsequent runs are scheduled every hour.
The sample indexes PDF and DOCX files; adjust `indexedFileNameExtensions` in the
JSON before creating the indexer if other formats are needed.

For document-library content, the mapping explicitly base64-encodes
`metadata_spo_site_library_item_id` into the document key. Lists/pages/mixed content
use a different key and additional configuration: do not switch container types
without consulting the article.

### 8. Verify ingestion and search

**Bash**

```bash
az rest --method get --resource https://search.azure.com \
  --url "${SEARCH_ENDPOINT}/indexers/sharepoint-indexer/status?api-version=${SEARCH_API_VERSION}"

az rest --method post --resource https://search.azure.com \
  --url "${SEARCH_ENDPOINT}/indexes/sharepoint-index/docs/search?api-version=${SEARCH_API_VERSION}" \
  --body '{"search":"*","count":true,"select":"id,metadata_spo_item_name,metadata_spo_item_path","top":5}'
```

**PowerShell 7+ (Windows equivalent)**

The local query file avoids differences in how PowerShell versions pass inline
JSON to native commands. It contains only the sample query, not credentials.

```powershell
az rest --method get --resource https://search.azure.com --url "${SEARCH_ENDPOINT}/indexers/sharepoint-indexer/status?api-version=${SEARCH_API_VERSION}"

$Query = @{
  search = "*"
  count = $true
  select = "id,metadata_spo_item_name,metadata_spo_item_path"
  top = 5
} | ConvertTo-Json
$Query | Set-Content -Path requests/sharepoint-query.local.json -Encoding utf8NoBOM
az rest --method post --resource https://search.azure.com --url "${SEARCH_ENDPOINT}/indexes/sharepoint-index/docs/search?api-version=${SEARCH_API_VERSION}" --body '@requests/sharepoint-query.local.json'
Remove-Item requests/sharepoint-query.local.json
```

Wait for `lastResult.status` to be `success`, inspect `itemsProcessed`,
`itemsFailed`, `errors`, and `warnings`, and confirm document count and names.
Search for a distinctive phrase from a sample document to verify extracted text.
Do not treat successful resource creation as successful SharePoint integration.

To trigger a subsequent run:

**Bash**

```bash
az rest --method post --resource https://search.azure.com \
  --url "${SEARCH_ENDPOINT}/indexers/sharepoint-indexer/run?api-version=${SEARCH_API_VERSION}"
```

**PowerShell 7+ (Windows equivalent)**

```powershell
az rest --method post --resource https://search.azure.com --url "${SEARCH_ENDPOINT}/indexers/sharepoint-indexer/run?api-version=${SEARCH_API_VERSION}"
```

Test a new file, an edit, and a deletion across subsequent successful runs.
The connector detects incremental changes and deletions. Folder renames can
break incremental tracking; the source guide documents that limitation.

## Troubleshooting and production boundaries

| Symptom | Check |
| --- | --- |
| Search request returns 401/403 | Correct Search tenant and token audience; operator's Search roles and propagation; API keys are disabled |
| SharePoint data-source type is rejected | Preview registration, service name, and supported preview API version |
| Indexer cannot authenticate | App consent, federated credential subject/audience, UAMI attachment and explicit data-source identity; distinguish both client IDs |
| App has no access to a selected site | Both consent for `Sites.Selected` and a separate permission grant on that site are required |
| Successful run indexes no documents | Default document library, correct site URL, PDF/DOCX filter, supported files, and app's site access |
| Conditional Access or network restrictions block indexing | Review documented connector limitations with administrators; do not bypass security policies |

Before any multi-user rollout, implement and test
[SharePoint ACL ingestion and query-time authorization](https://learn.microsoft.com/en-us/azure/search/search-indexer-sharepoint-access-control-lists).
Indexing permissions are not end-user query permissions. ACL ingestion has its own
permission matrix, credential rules, and group limitations; this baseline must not
be presented as permission-trimmed search.

When the demo is finished, an authorized owner should review and delete the demo
resource group to stop ongoing Search charges. Review its contents first; deletion
removes the Foundry project and Search indexes. Entra app registrations and their
consent/site grants are separate from the resource group and require separate
administrator cleanup.
