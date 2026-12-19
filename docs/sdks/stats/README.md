# Billing.Credits.Stats

## Overview

### Available Operations

* [list](#list) - Get credit balance and consumption

## list

Get credit balance totals, consumption totals, and contract date ranges for the specified Organization.

### Example Usage

<!-- UsageSnippet language="python" operationID="v1.billing.getCreditsStats" method="get" path="/v1/organizations/{organizationId}/billing/credits/stats" -->
```python
from cribl_mgmt_plane import CriblMgmtPlane, models
import os


with CriblMgmtPlane(
    security=models.Security(
        client_oauth=models.SchemeClientOauth(
            client_id=os.getenv("CRIBLMGMTPLANE_CLIENT_ID", ""),
            client_secret=os.getenv("CRIBLMGMTPLANE_CLIENT_SECRET", ""),
            token_url=os.getenv("CRIBLMGMTPLANE_TOKEN_URL", ""),
            audience="https://api.cribl.cloud",
        ),
    ),
) as cmp_client:

    res = cmp_client.billing.credits.stats.list(organization_id="<id>", include_workspaces=True, offset=0, limit=10)

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                                                                                                                               | Type                                                                                                                                                                                                    | Required                                                                                                                                                                                                | Description                                                                                                                                                                                             | Example                                                                                                                                                                                                 |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `organization_id`                                                                                                                                                                                       | *str*                                                                                                                                                                                                   | :heavy_check_mark:                                                                                                                                                                                      | The <code>id</code> of the Organization.                                                                                                                                                                |                                                                                                                                                                                                         |
| `include_workspaces`                                                                                                                                                                                    | *Optional[bool]*                                                                                                                                                                                        | :heavy_minus_sign:                                                                                                                                                                                      | Set to <code>true</code> to include per-Workspace credit consumption in the response. Otherwise, <code>false</code> (default).                                                                          | true                                                                                                                                                                                                    |
| `offset`                                                                                                                                                                                                | *Optional[int]*                                                                                                                                                                                         | :heavy_minus_sign:                                                                                                                                                                                      | Starting point from which to retrieve Workspaces for this request. Use with  <code>limit</code> to paginate the response into manageable batches. Requires <code>includeWorkspaces=true</code>.         | 0                                                                                                                                                                                                       |
| `limit`                                                                                                                                                                                                 | *Optional[int]*                                                                                                                                                                                         | :heavy_minus_sign:                                                                                                                                                                                      | Maximum number of Workspaces to return in the response for this request. Use with  <code>offset</code> to paginate the response into manageable batches. Requires <code>includeWorkspaces=true</code>.  | 10                                                                                                                                                                                                      |
| `retries`                                                                                                                                                                                               | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                                                                                                                        | :heavy_minus_sign:                                                                                                                                                                                      | Configuration to override the default retry behavior of the client.                                                                                                                                     |                                                                                                                                                                                                         |

### Response

**[models.V1BillingGetCreditsStatsResponse](../../models/v1billinggetcreditsstatsresponse.md)**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.APIError | 4XX, 5XX        | \*/\*           |