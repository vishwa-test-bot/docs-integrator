---
connector: true
connector_name: "hubspot.crm.engagement.meeting"
toc_max_heading_level: 4
---

# Actions

The `ballerinax/hubspot.crm.engagement.meeting` package exposes the following clients:

Available clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Manage HubSpot CRM meeting engagement records — create, retrieve, update, archive, batch process, and search meetings |

---

## Client

The `Client` provides operations for managing HubSpot meeting engagement records, including creating, retrieving, updating, archiving, listing, batch processing, and searching meetings.

### Configuration

**ConnectionConfig**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `auth` | <code>http:BearerTokenConfig&#124;OAuth2RefreshTokenGrantConfig&#124;ApiKeysConfig</code> | Required | Authentication configuration for communicating with the HubSpot Meetings API |
| `httpVersion` | <code>http:HttpVersion</code> | <code>http:HTTP_2_0</code> | The HTTP version understood by the client |
| `http1Settings` | <code>http:ClientHttp1Settings</code> | <code>&#123;&#125;</code> | Configurations related to HTTP/1.x protocol |
| `http2Settings` | <code>http:ClientHttp2Settings</code> | <code>&#123;&#125;</code> | Configurations related to HTTP/2 protocol |
| `timeout` | <code>decimal</code> | <code>30</code> | Maximum time in seconds to wait for a response before closing the connection |
| `forwarded` | <code>string</code> | <code>"disable"</code> | The choice of setting `forwarded`/`x-forwarded` header |
| `followRedirects` | <code>http:FollowRedirects</code> | — | Configurations associated with redirection |
| `poolConfig` | <code>http:PoolConfiguration</code> | — | Configurations associated with request pooling |
| `cache` | <code>http:CacheConfig</code> | <code>&#123;&#125;</code> | HTTP caching related configurations |
| `compression` | <code>http:Compression</code> | <code>http:COMPRESSION_AUTO</code> | Specifies the way of handling the compression (`accept-encoding`) header |
| `circuitBreaker` | <code>http:CircuitBreakerConfig</code> | — | Configurations associated with the Circuit Breaker behaviour |
| `retryConfig` | <code>http:RetryConfig</code> | — | Configurations associated with retrying |
| `cookieConfig` | <code>http:CookieConfig</code> | — | Configurations associated with cookies |
| `responseLimits` | <code>http:ResponseLimitConfigs</code> | <code>&#123;&#125;</code> | Configurations associated with inbound response size limits |
| `secureSocket` | <code>http:ClientSecureSocket</code> | — | SSL/TLS-related options |
| `proxy` | <code>http:ProxyConfig</code> | — | Proxy server related options |
| `socketConfig` | <code>http:ClientSocketConfig</code> | <code>&#123;&#125;</code> | Settings related to client socket configuration |
| `validation` | <code>boolean</code> | <code>true</code> | Enables inbound payload validation provided by the constraint package |
| `laxDataBinding` | <code>boolean</code> | <code>true</code> | Enables relaxed data binding; `nil` values are treated as optional and absent fields are handled as `nilable` types |

### Initializing the client

```ballerina
import ballerinax/hubspot.crm.engagement.meeting as meeting;

meeting:ConnectionConfig config = {
    auth: {
        clientId: "<clientId>",
        clientSecret: "<clientSecret>",
        refreshToken: "<refreshToken>"
    }
};
meeting:Client client = check new (config);
```

### Operations

#### Individual Record Operations

<details>
<summary>Create a meeting</summary>

<div>

**Signature:** `post /`

Creates a new meeting engagement record in HubSpot CRM with the specified properties and optional associations to other CRM objects.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>SimplePublicObjectInputForCreate</code> | Yes | The meeting properties and associations to create |

**Returns:** `SimplePublicObject|error`

**Sample code:**

```ballerina
meeting:SimplePublicObjectInputForCreate payload = {
    properties: {
        "hs_timestamp": "2025-03-23T01:02:44.872Z",
        "hs_meeting_title": "Intro meeting",
        "hs_meeting_body": "The first meeting to discuss options",
        "hs_meeting_location": "Remote",
        "hs_meeting_start_time": "2025-03-23T01:00:00.000Z",
        "hs_meeting_end_time": "2025-03-23T01:30:00.000Z",
        "hs_meeting_outcome": "SCHEDULED"
    },
    associations: [
        {
            to: {id: "67890"},
            types: [{associationCategory: "HUBSPOT_DEFINED", associationTypeId: 200}]
        }
    ]
};
meeting:SimplePublicObject result = check client->/.post(payload);
```

**Sample response:**

```json
{
  "id": "12345",
  "properties": {
    "hs_timestamp": "2025-03-23T01:02:44.872Z",
    "hs_meeting_title": "Intro meeting",
    "hs_meeting_body": "The first meeting to discuss options",
    "hs_meeting_location": "Remote",
    "hs_meeting_start_time": "2025-03-23T01:00:00.000Z",
    "hs_meeting_end_time": "2025-03-23T01:30:00.000Z",
    "hs_meeting_outcome": "SCHEDULED"
  },
  "createdAt": "2025-03-23T01:02:44.872Z",
  "updatedAt": "2025-03-23T01:02:44.872Z",
  "archived": false
}
```

</div>
</details>

<details>
<summary>Retrieve a meeting by ID</summary>

<div>

**Signature:** `get /[meetingId]`

Retrieves a single meeting record by its unique ID, with optional selection of properties, property history, and associated objects.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `meetingId` | <code>string</code> | Yes | The unique ID of the meeting to retrieve |
| `properties` | <code>string[]</code> | No | Properties to return in the response |
| `propertiesWithHistory` | <code>string[]</code> | No | Properties to return along with their historical values |
| `associations` | <code>string[]</code> | No | Object types to retrieve associated IDs for |
| `archived` | <code>boolean</code> | No | Whether to return only archived results (default: `false`) |
| `idProperty` | <code>string</code> | No | The name of a unique property to use as the record identifier |

**Returns:** `SimplePublicObjectWithAssociations|error`

**Sample code:**

```ballerina
meeting:SimplePublicObjectWithAssociations result = check client->/["12345"]();
```

**Sample response:**

```json
{
  "id": "12345",
  "properties": {
    "hs_meeting_title": "Intro meeting",
    "hs_timestamp": "2025-03-23T01:02:44.872Z",
    "hs_meeting_start_time": "2025-03-23T01:00:00.000Z",
    "hs_meeting_end_time": "2025-03-23T01:30:00.000Z",
    "hs_meeting_outcome": "SCHEDULED"
  },
  "associations": {
    "contacts": {
      "results": [
        {"id": "67890", "type": "meeting_to_contact"}
      ]
    }
  },
  "createdAt": "2025-03-23T01:02:44.872Z",
  "updatedAt": "2025-03-23T01:02:44.872Z",
  "archived": false
}
```

</div>
</details>

<details>
<summary>Partially update a meeting</summary>

<div>

**Signature:** `patch /[meetingId]`

Partially updates an existing meeting record. Only the specified properties are changed; unspecified fields are left unchanged.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `meetingId` | <code>string</code> | Yes | The unique ID of the meeting to update |
| `payload` | <code>SimplePublicObjectInput</code> | Yes | The meeting properties to update |
| `idProperty` | <code>string</code> | No | The name of a unique property to use as the record identifier |

**Returns:** `SimplePublicObject|error`

**Sample code:**

```ballerina
meeting:SimplePublicObjectInput payload = {
    properties: {
        "hs_meeting_title": "Intro meeting updated",
        "hs_timestamp": "2025-05-23T01:02:44.872Z"
    }
};
meeting:SimplePublicObject result = check client->/["12345"].patch(payload);
```

**Sample response:**

```json
{
  "id": "12345",
  "properties": {
    "hs_meeting_title": "Intro meeting updated",
    "hs_timestamp": "2025-05-23T01:02:44.872Z"
  },
  "createdAt": "2025-03-23T01:02:44.872Z",
  "updatedAt": "2025-05-23T01:02:44.872Z",
  "archived": false
}
```

</div>
</details>

<details>
<summary>Archive a meeting by ID</summary>

<div>

**Signature:** `delete /[meetingId]`

Archives (soft-deletes) a meeting record by its unique ID. Archived meetings can be retrieved by setting `archived = true` in list or read operations.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `meetingId` | <code>string</code> | Yes | The unique ID of the meeting to archive |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->/["12345"].delete();
```

</div>
</details>

<details>
<summary>List a page of meetings</summary>

<div>

**Signature:** `get /`

Returns a paginated list of meeting records with optional property selection, association retrieval, and cursor-based forward pagination.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `limit` | <code>int:Signed32</code> | No | Maximum number of results to display per page (default: `10`) |
| `after` | <code>string</code> | No | Paging cursor token from the previous response (`paging.next.after`) to fetch the next page |
| `properties` | <code>string[]</code> | No | Properties to return in the response |
| `propertiesWithHistory` | <code>string[]</code> | No | Properties to return along with their historical values |
| `associations` | <code>string[]</code> | No | Object types to retrieve associated IDs for |
| `archived` | <code>boolean</code> | No | Whether to return only archived results (default: `false`) |

**Returns:** `CollectionResponseSimplePublicObjectWithAssociationsForwardPaging|error`

**Sample code:**

```ballerina
meeting:CollectionResponseSimplePublicObjectWithAssociationsForwardPaging result = check client->/;
```

**Sample response:**

```json
{
  "results": [
    {
      "id": "12345",
      "properties": {
        "hs_meeting_title": "Intro meeting",
        "hs_timestamp": "2025-03-23T01:02:44.872Z",
        "hs_meeting_outcome": "SCHEDULED"
      },
      "createdAt": "2025-03-23T01:02:44.872Z",
      "updatedAt": "2025-03-23T01:02:44.872Z",
      "archived": false
    }
  ],
  "paging": {
    "next": {
      "after": "abc123",
      "link": "https://api.hubapi.com/crm/v3/objects/meetings?after=abc123"
    }
  }
}
```

</div>
</details>

#### Batch Operations

<details>
<summary>Read a batch of meetings</summary>

<div>

**Signature:** `post /batch/read`

Reads a batch of meeting records by their IDs in a single request, returning their properties and optional property history.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BatchReadInputSimplePublicObjectId</code> | Yes | Batch read input containing the IDs, properties, and optional property history to retrieve |
| `archived` | <code>boolean</code> | No | Whether to return only archived results (default: `false`) |

**Returns:** `BatchResponseSimplePublicObject|BatchResponseSimplePublicObjectWithErrors|error`

**Sample code:**

```ballerina
meeting:BatchReadInputSimplePublicObjectId payload = {
    inputs: [{id: "12345"}, {id: "67890"}],
    properties: ["hs_meeting_title", "hs_timestamp"],
    propertiesWithHistory: []
};
meeting:BatchResponseSimplePublicObject|meeting:BatchResponseSimplePublicObjectWithErrors result = check client->/batch/read.post(payload);
```

**Sample response:**

```json
{
  "status": "COMPLETE",
  "results": [
    {
      "id": "12345",
      "properties": {
        "hs_meeting_title": "Intro meeting",
        "hs_timestamp": "2025-03-23T01:02:44.872Z"
      },
      "createdAt": "2025-03-23T01:02:44.872Z",
      "updatedAt": "2025-03-23T01:02:44.872Z",
      "archived": false
    }
  ],
  "startedAt": "2025-03-23T01:02:44.000Z",
  "completedAt": "2025-03-23T01:02:44.120Z"
}
```

</div>
</details>

<details>
<summary>Create a batch of meetings</summary>

<div>

**Signature:** `post /batch/create`

Creates multiple meeting records in a single batch request.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BatchInputSimplePublicObjectInputForCreate</code> | Yes | Batch input containing the list of meetings to create |

**Returns:** `BatchResponseSimplePublicObject|BatchResponseSimplePublicObjectWithErrors|error`

**Sample code:**

```ballerina
meeting:BatchInputSimplePublicObjectInputForCreate payload = {
    inputs: [
        {
            properties: {
                "hs_timestamp": "2025-03-23T01:02:44.872Z",
                "hs_meeting_title": "Team Sync",
                "hs_meeting_outcome": "SCHEDULED"
            },
            associations: []
        }
    ]
};
meeting:BatchResponseSimplePublicObject|meeting:BatchResponseSimplePublicObjectWithErrors result = check client->/batch/create.post(payload);
```

**Sample response:**

```json
{
  "status": "COMPLETE",
  "results": [
    {
      "id": "12345",
      "properties": {
        "hs_timestamp": "2025-03-23T01:02:44.872Z",
        "hs_meeting_title": "Team Sync",
        "hs_meeting_outcome": "SCHEDULED"
      },
      "createdAt": "2025-03-23T01:02:44.872Z",
      "updatedAt": "2025-03-23T01:02:44.872Z",
      "archived": false
    }
  ],
  "startedAt": "2025-03-23T01:02:44.000Z",
  "completedAt": "2025-03-23T01:02:44.180Z"
}
```

</div>
</details>

<details>
<summary>Update a batch of meetings</summary>

<div>

**Signature:** `post /batch/update`

Updates multiple existing meeting records in a single batch request.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BatchInputSimplePublicObjectBatchInput</code> | Yes | Batch input containing the list of meeting IDs and their updated properties |

**Returns:** `BatchResponseSimplePublicObject|BatchResponseSimplePublicObjectWithErrors|error`

**Sample code:**

```ballerina
meeting:BatchInputSimplePublicObjectBatchInput payload = {
    inputs: [
        {
            id: "12345",
            properties: {"hs_timestamp": "2025-05-23T01:02:44.872Z"}
        }
    ]
};
meeting:BatchResponseSimplePublicObject|meeting:BatchResponseSimplePublicObjectWithErrors result = check client->/batch/update.post(payload);
```

**Sample response:**

```json
{
  "status": "COMPLETE",
  "results": [
    {
      "id": "12345",
      "properties": {
        "hs_timestamp": "2025-05-23T01:02:44.872Z"
      },
      "createdAt": "2025-03-23T01:02:44.872Z",
      "updatedAt": "2025-05-23T01:02:44.872Z",
      "archived": false
    }
  ],
  "startedAt": "2025-05-23T01:02:44.000Z",
  "completedAt": "2025-05-23T01:02:44.160Z"
}
```

</div>
</details>

<details>
<summary>Archive a batch of meetings by ID</summary>

<div>

**Signature:** `post /batch/archive`

Archives multiple meeting records by their IDs in a single batch request.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BatchInputSimplePublicObjectId</code> | Yes | Batch input containing the IDs of meetings to archive |

**Returns:** `error?`

**Sample code:**

```ballerina
meeting:BatchInputSimplePublicObjectId payload = {
    inputs: [{id: "12345"}, {id: "67890"}]
};
check client->/batch/archive.post(payload);
```

</div>
</details>

<details>
<summary>Upsert a batch of meetings</summary>

<div>

**Signature:** `post /batch/upsert`

Creates or updates a batch of meeting records. If a record matching the given ID exists it is updated; otherwise a new record is created.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BatchInputSimplePublicObjectBatchInputUpsert</code> | Yes | Batch input containing the list of meetings to upsert |

**Returns:** `BatchResponseSimplePublicUpsertObject|BatchResponseSimplePublicUpsertObjectWithErrors|error`

**Sample code:**

```ballerina
meeting:BatchInputSimplePublicObjectBatchInputUpsert payload = {
    inputs: [
        {
            id: "12345",
            properties: {"hs_meeting_title": "Updated Team Sync"}
        }
    ]
};
meeting:BatchResponseSimplePublicUpsertObject|meeting:BatchResponseSimplePublicUpsertObjectWithErrors result = check client->/batch/upsert.post(payload);
```

**Sample response:**

```json
{
  "status": "COMPLETE",
  "results": [
    {
      "id": "12345",
      "properties": {
        "hs_meeting_title": "Updated Team Sync"
      },
      "new": false,
      "createdAt": "2025-03-23T01:02:44.872Z",
      "updatedAt": "2025-05-23T01:02:44.872Z"
    }
  ],
  "startedAt": "2025-05-23T01:02:44.000Z",
  "completedAt": "2025-05-23T01:02:44.150Z"
}
```

</div>
</details>

#### Search Operations

<details>
<summary>Search for meetings</summary>

<div>

**Signature:** `post /search`

Searches for meeting records using full-text queries, property filters, sort orders, and pagination.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>PublicObjectSearchRequest</code> | Yes | Search request containing the query string, filter groups, sort fields, property selection, and pagination options |

**Returns:** `CollectionResponseWithTotalSimplePublicObjectForwardPaging|error`

**Sample code:**

```ballerina
meeting:PublicObjectSearchRequest payload = {
    query: "team sync",
    'limit: 10,
    filterGroups: [
        {
            filters: [
                {
                    propertyName: "hs_meeting_outcome",
                    operator: "EQ",
                    value: "SCHEDULED"
                }
            ]
        }
    ],
    sorts: ["hs_timestamp"],
    properties: ["hs_meeting_title", "hs_timestamp", "hs_meeting_outcome"]
};
meeting:CollectionResponseWithTotalSimplePublicObjectForwardPaging result = check client->/search.post(payload);
```

**Sample response:**

```json
{
  "total": 2,
  "results": [
    {
      "id": "12345",
      "properties": {
        "hs_meeting_title": "Team Sync",
        "hs_timestamp": "2025-03-23T01:02:44.872Z",
        "hs_meeting_outcome": "SCHEDULED"
      },
      "createdAt": "2025-03-23T01:02:44.872Z",
      "updatedAt": "2025-03-23T01:02:44.872Z",
      "archived": false
    },
    {
      "id": "67890",
      "properties": {
        "hs_meeting_title": "Team Sync Follow-up",
        "hs_timestamp": "2025-04-05T10:00:00.000Z",
        "hs_meeting_outcome": "SCHEDULED"
      },
      "createdAt": "2025-04-01T09:00:00.000Z",
      "updatedAt": "2025-04-01T09:00:00.000Z",
      "archived": false
    }
  ],
  "paging": {
    "next": {
      "after": "def456"
    }
  }
}
```

</div>
</details>