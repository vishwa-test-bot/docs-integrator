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
| [`Client`](#client) | Manage HubSpot CRM meeting engagements — create, retrieve, update, delete, batch process, and search meeting records via the HubSpot CRM v3 Meetings API |

---

## Client

Manages HubSpot CRM meeting engagements, supporting individual record CRUD operations, high-throughput batch workflows, and flexible search across the HubSpot CRM v3 Meetings API.

### Configuration

**ConnectionConfig**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `auth` | <code>http:BearerTokenConfig&#124;OAuth2RefreshTokenGrantConfig&#124;ApiKeysConfig</code> | Required | Authentication configuration — OAuth 2.0 bearer token, refresh token grant, or private app API key |
| `httpVersion` | <code>http:HttpVersion</code> | <code>http:HTTP_2_0</code> | The HTTP version understood by the client |
| `http1Settings` | <code>http:ClientHttp1Settings</code> | <code>&#123;&#125;</code> | Configurations related to HTTP/1.x protocol |
| `http2Settings` | <code>http:ClientHttp2Settings</code> | <code>&#123;&#125;</code> | Configurations related to HTTP/2 protocol |
| `timeout` | <code>decimal</code> | <code>30</code> | The maximum time to wait (in seconds) for a response before closing the connection |
| `forwarded` | <code>string</code> | <code>"disable"</code> | The choice of setting `forwarded`/`x-forwarded` header |
| `followRedirects` | <code>http:FollowRedirects</code> | — | Configurations associated with redirection |
| `poolConfig` | <code>http:PoolConfiguration</code> | — | Configurations associated with request pooling |
| `cache` | <code>http:CacheConfig</code> | <code>&#123;&#125;</code> | HTTP caching related configurations |
| `compression` | <code>http:Compression</code> | <code>http:COMPRESSION_AUTO</code> | Specifies the way of handling the `accept-encoding` header |
| `circuitBreaker` | <code>http:CircuitBreakerConfig</code> | — | Configurations associated with the behaviour of the Circuit Breaker |
| `retryConfig` | <code>http:RetryConfig</code> | — | Configurations associated with retrying |
| `cookieConfig` | <code>http:CookieConfig</code> | — | Configurations associated with cookies |
| `responseLimits` | <code>http:ResponseLimitConfigs</code> | <code>&#123;&#125;</code> | Configurations associated with inbound response size limits |
| `secureSocket` | <code>http:ClientSecureSocket</code> | — | SSL/TLS-related options |
| `proxy` | <code>http:ProxyConfig</code> | — | Proxy server related options |
| `socketConfig` | <code>http:ClientSocketConfig</code> | <code>&#123;&#125;</code> | Provides settings related to client socket configuration |
| `validation` | <code>boolean</code> | <code>true</code> | Enables inbound payload validation via the constraint package |
| `laxDataBinding` | <code>boolean</code> | <code>true</code> | When enabled, `nil` values are treated as optional and absent fields as nilable types |

**OAuth2RefreshTokenGrantConfig**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `refreshUrl` | <code>string</code> | <code>"https://api.hubapi.com/oauth/v1/token"</code> | The HubSpot OAuth 2.0 token refresh endpoint |

**ApiKeysConfig**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `privateAppLegacy` | <code>string</code> | Required | Legacy private app API key |
| `privateApp` | <code>string</code> | Required | Private app API key |

### Initializing the client

```ballerina
import ballerinax/hubspot.crm.engagement.meeting as hsmeeting;

hsmeeting:ConnectionConfig config = {
    auth: {
        clientId: "<clientId>",
        clientSecret: "<clientSecret>",
        refreshToken: "<refreshToken>"
    }
};
hsmeeting:Client client = check new (config);
```

### Operations

#### Individual Meeting Operations

<details>
<summary>Create a meeting</summary>

<div>

**Signature:** `post /`

Creates a new meeting engagement record in HubSpot CRM with the specified properties and optional associations to other CRM objects.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>SimplePublicObjectInputForCreate</code> | Yes | Meeting properties and associations to create |
| `headers` | <code>map<string&#124;string[]></code> | No | Additional headers to include in the request |

**Returns:** `SimplePublicObject|error`

**Sample code:**

```ballerina
hsmeeting:SimplePublicObjectInputForCreate payload = {
    properties: {
        "hs_timestamp": "2025-03-23T01:02:44.872Z",
        "hs_meeting_title": "Intro meeting",
        "hs_meeting_body": "Discussion of options",
        "hs_meeting_start_time": "2025-03-23T01:00:00.000Z",
        "hs_meeting_end_time": "2025-03-23T02:00:00.000Z",
        "hs_meeting_outcome": "SCHEDULED"
    },
    associations: []
};
hsmeeting:SimplePublicObject result = check client->/.post(payload);
```

**Sample response:**

```json
{
  "id": "12345",
  "properties": {
    "hs_meeting_title": "Intro meeting",
    "hs_timestamp": "2025-03-23T01:02:44.872Z",
    "hs_meeting_outcome": "SCHEDULED"
  },
  "createdAt": "2024-01-15T10:30:00.000Z",
  "updatedAt": "2024-01-15T10:30:00.000Z",
  "archived": false
}
```

</div>
</details>

<details>
<summary>List a page of meetings</summary>

<div>

**Signature:** `get /`

Retrieves a paginated list of meeting records with optional property filtering and association data.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map<string&#124;string[]></code> | No | Additional headers to include in the request |
| `limit` | <code>int</code> | No | Maximum number of results to return per page |
| `after` | <code>string</code> | No | Cursor token for fetching the next page |
| `properties` | <code>string[]</code> | No | List of property names to include in the response |
| `propertiesWithHistory` | <code>string[]</code> | No | List of properties to return along with their historical values |
| `associations` | <code>string[]</code> | No | List of object types to include associated IDs for |
| `archived` | <code>boolean</code> | No | Whether to include archived records in results |

**Returns:** `CollectionResponseSimplePublicObjectWithAssociationsForwardPaging|error`

**Sample code:**

```ballerina
hsmeeting:CollectionResponseSimplePublicObjectWithAssociationsForwardPaging result = check client->/();
```

**Sample response:**

```json
{
  "results": [
    {
      "id": "12345",
      "properties": {
        "hs_meeting_title": "Intro meeting",
        "hs_timestamp": "2025-03-23T01:02:44.872Z"
      },
      "createdAt": "2024-01-15T10:30:00.000Z",
      "updatedAt": "2024-01-15T10:30:00.000Z",
      "archived": false
    }
  ],
  "paging": {
    "next": {
      "after": "NTI1Cg%3D%3D",
      "link": "?after=NTI1Cg%3D%3D"
    }
  }
}
```

</div>
</details>

<details>
<summary>Retrieve a meeting by ID</summary>

<div>

**Signature:** `get /[meetingId]`

Fetches a single meeting record by its unique identifier, including optional property selection and association data.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `meetingId` | <code>string</code> | Yes | The unique ID of the meeting to retrieve |
| `headers` | <code>map<string&#124;string[]></code> | No | Additional headers to include in the request |
| `properties` | <code>string[]</code> | No | List of property names to include in the response |
| `propertiesWithHistory` | <code>string[]</code> | No | List of properties to return along with their historical values |
| `associations` | <code>string[]</code> | No | List of object types to include associated IDs for |
| `archived` | <code>boolean</code> | No | Whether to return the record even if it is archived |
| `idProperty` | <code>string</code> | No | The name of a property whose values are used as unique identifiers instead of the record ID |

**Returns:** `SimplePublicObjectWithAssociations|error`

**Sample code:**

```ballerina
hsmeeting:SimplePublicObjectWithAssociations result = check client->/["12345"]();
```

**Sample response:**

```json
{
  "id": "12345",
  "properties": {
    "hs_meeting_title": "Intro meeting",
    "hs_timestamp": "2025-03-23T01:02:44.872Z",
    "hs_meeting_outcome": "SCHEDULED"
  },
  "createdAt": "2024-01-15T10:30:00.000Z",
  "updatedAt": "2024-01-15T10:30:00.000Z",
  "archived": false,
  "associations": {}
}
```

</div>
</details>

<details>
<summary>Partially update a meeting</summary>

<div>

**Signature:** `patch /[meetingId]`

Updates one or more properties of an existing meeting record without replacing the entire object.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `meetingId` | <code>string</code> | Yes | The unique ID of the meeting to update |
| `payload` | <code>SimplePublicObjectInput</code> | Yes | Properties to update on the meeting |
| `headers` | <code>map<string&#124;string[]></code> | No | Additional headers to include in the request |
| `idProperty` | <code>string</code> | No | The name of a property whose values are used as unique identifiers instead of the record ID |

**Returns:** `SimplePublicObject|error`

**Sample code:**

```ballerina
hsmeeting:SimplePublicObjectInput payload = {
    properties: {
        "hs_meeting_title": "Intro meeting updated",
        "hs_timestamp": "2025-05-23T01:02:44.872Z"
    }
};
hsmeeting:SimplePublicObject result = check client->/["12345"].patch(payload);
```

**Sample response:**

```json
{
  "id": "12345",
  "properties": {
    "hs_meeting_title": "Intro meeting updated",
    "hs_timestamp": "2025-05-23T01:02:44.872Z"
  },
  "createdAt": "2024-01-15T10:30:00.000Z",
  "updatedAt": "2024-01-15T11:00:00.000Z",
  "archived": false
}
```

</div>
</details>

<details>
<summary>Archive a meeting by ID</summary>

<div>

**Signature:** `delete /[meetingId]`

Archives a meeting record by its unique identifier. Archived records are excluded from list and search results by default but can be retrieved with the `archived` query parameter.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `meetingId` | <code>string</code> | Yes | The unique ID of the meeting to archive |
| `headers` | <code>map<string&#124;string[]></code> | No | Additional headers to include in the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->/["12345"].delete();
```

</div>
</details>

#### Batch Operations

<details>
<summary>Create a batch of meetings</summary>

<div>

**Signature:** `post /batch/create`

Creates multiple meeting engagement records in a single API call.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BatchInputSimplePublicObjectInputForCreate</code> | Yes | A list of meeting objects with their properties and associations to create |
| `headers` | <code>map<string&#124;string[]></code> | No | Additional headers to include in the request |

**Returns:** `BatchResponseSimplePublicObject|BatchResponseSimplePublicObjectWithErrors|error`

**Sample code:**

```ballerina
hsmeeting:BatchInputSimplePublicObjectInputForCreate payload = {
    inputs: [
        {
            properties: {
                "hs_timestamp": "2025-03-23T01:02:44.872Z",
                "hs_meeting_title": "Team sync"
            },
            associations: []
        }
    ]
};
hsmeeting:BatchResponseSimplePublicObject result = check client->/batch/create.post(payload);
```

**Sample response:**

```json
{
  "status": "COMPLETE",
  "results": [
    {
      "id": "12345",
      "properties": {
        "hs_meeting_title": "Team sync",
        "hs_timestamp": "2025-03-23T01:02:44.872Z"
      },
      "createdAt": "2024-01-15T10:30:00.000Z",
      "updatedAt": "2024-01-15T10:30:00.000Z",
      "archived": false
    }
  ],
  "startedAt": "2024-01-15T10:30:00.000Z",
  "completedAt": "2024-01-15T10:30:01.000Z"
}
```

</div>
</details>

<details>
<summary>Read a batch of meetings</summary>

<div>

**Signature:** `post /batch/read`

Retrieves multiple meeting records by their IDs in a single API call.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BatchReadInputSimplePublicObjectId</code> | Yes | List of meeting IDs and the properties to retrieve |
| `headers` | <code>map<string&#124;string[]></code> | No | Additional headers to include in the request |
| `archived` | <code>boolean</code> | No | Whether to return archived records |

**Returns:** `BatchResponseSimplePublicObject|BatchResponseSimplePublicObjectWithErrors|error`

**Sample code:**

```ballerina
hsmeeting:BatchReadInputSimplePublicObjectId payload = {
    inputs: [{"id": "12345"}],
    properties: ["hs_timestamp", "hs_meeting_title"],
    propertiesWithHistory: []
};
hsmeeting:BatchResponseSimplePublicObject|hsmeeting:BatchResponseSimplePublicObjectWithErrors result = check client->/batch/read.post(payload);
```

**Sample response:**

```json
{
  "status": "COMPLETE",
  "results": [
    {
      "id": "12345",
      "properties": {
        "hs_meeting_title": "Team sync",
        "hs_timestamp": "2025-03-23T01:02:44.872Z"
      },
      "createdAt": "2024-01-15T10:30:00.000Z",
      "updatedAt": "2024-01-15T10:30:00.000Z",
      "archived": false
    }
  ],
  "startedAt": "2024-01-15T10:30:00.000Z",
  "completedAt": "2024-01-15T10:30:01.000Z"
}
```

</div>
</details>

<details>
<summary>Update a batch of meetings</summary>

<div>

**Signature:** `post /batch/update`

Updates properties on multiple existing meeting records in a single API call.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BatchInputSimplePublicObjectBatchInput</code> | Yes | List of meeting IDs and the updated properties for each |
| `headers` | <code>map<string&#124;string[]></code> | No | Additional headers to include in the request |

**Returns:** `BatchResponseSimplePublicObject|BatchResponseSimplePublicObjectWithErrors|error`

**Sample code:**

```ballerina
hsmeeting:BatchInputSimplePublicObjectBatchInput payload = {
    inputs: [
        {
            id: "12345",
            properties: {
                "hs_timestamp": "2025-05-23T01:02:44.872Z"
            }
        }
    ]
};
hsmeeting:BatchResponseSimplePublicObject|hsmeeting:BatchResponseSimplePublicObjectWithErrors result = check client->/batch/update.post(payload);
```

**Sample response:**

```json
{
  "status": "COMPLETE",
  "results": [
    {
      "id": "12345",
      "properties": {
        "hs_meeting_title": "Team sync",
        "hs_timestamp": "2025-05-23T01:02:44.872Z"
      },
      "createdAt": "2024-01-15T10:30:00.000Z",
      "updatedAt": "2024-01-15T11:00:00.000Z",
      "archived": false
    }
  ],
  "startedAt": "2024-01-15T10:30:00.000Z",
  "completedAt": "2024-01-15T10:30:01.000Z"
}
```

</div>
</details>

<details>
<summary>Upsert a batch of meetings</summary>

<div>

**Signature:** `post /batch/upsert`

Creates or updates multiple meeting records in a single API call, using a specified unique property to determine whether each input should create a new record or update an existing one.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BatchInputSimplePublicObjectBatchInputUpsert</code> | Yes | List of meeting objects to create or update, each with a unique identifier property |
| `headers` | <code>map<string&#124;string[]></code> | No | Additional headers to include in the request |

**Returns:** `BatchResponseSimplePublicUpsertObject|BatchResponseSimplePublicUpsertObjectWithErrors|error`

**Sample code:**

```ballerina
hsmeeting:BatchInputSimplePublicObjectBatchInputUpsert payload = {
    inputs: [
        {
            idProperty: "hs_unique_creation_key",
            id: "unique-key-123",
            properties: {
                "hs_meeting_title": "Team sync",
                "hs_timestamp": "2025-03-23T01:02:44.872Z"
            }
        }
    ]
};
hsmeeting:BatchResponseSimplePublicUpsertObject|hsmeeting:BatchResponseSimplePublicUpsertObjectWithErrors result = check client->/batch/upsert.post(payload);
```

**Sample response:**

```json
{
  "status": "COMPLETE",
  "results": [
    {
      "id": "12345",
      "properties": {
        "hs_meeting_title": "Team sync",
        "hs_timestamp": "2025-03-23T01:02:44.872Z"
      },
      "createdAt": "2024-01-15T10:30:00.000Z",
      "updatedAt": "2024-01-15T10:30:00.000Z",
      "new": true
    }
  ],
  "startedAt": "2024-01-15T10:30:00.000Z",
  "completedAt": "2024-01-15T10:30:01.000Z"
}
```

</div>
</details>

<details>
<summary>Archive a batch of meetings by ID</summary>

<div>

**Signature:** `post /batch/archive`

Archives multiple meeting records by their IDs in a single API call.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BatchInputSimplePublicObjectId</code> | Yes | List of meeting IDs to archive |
| `headers` | <code>map<string&#124;string[]></code> | No | Additional headers to include in the request |

**Returns:** `error?`

**Sample code:**

```ballerina
hsmeeting:BatchInputSimplePublicObjectId payload = {
    inputs: [{"id": "12345"}, {"id": "67890"}]
};
check client->/batch/archive.post(payload);
```

</div>
</details>

#### Search

<details>
<summary>Search for meetings</summary>

<div>

**Signature:** `post /search`

Searches for meeting records using flexible filter criteria, sorting options, and property selection, with forward-paging support for large result sets.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>PublicObjectSearchRequest</code> | Yes | Search query containing filters, sorts, pagination cursor, and property selection |
| `headers` | <code>map<string&#124;string[]></code> | No | Additional headers to include in the request |

**Returns:** `CollectionResponseWithTotalSimplePublicObjectForwardPaging|error`

**Sample code:**

```ballerina
hsmeeting:PublicObjectSearchRequest payload = {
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
    properties: ["hs_meeting_title", "hs_timestamp", "hs_meeting_outcome"]
};
hsmeeting:CollectionResponseWithTotalSimplePublicObjectForwardPaging result = check client->/search.post(payload);
```

**Sample response:**

```json
{
  "total": 1,
  "results": [
    {
      "id": "12345",
      "properties": {
        "hs_meeting_title": "Intro meeting",
        "hs_timestamp": "2025-03-23T01:02:44.872Z",
        "hs_meeting_outcome": "SCHEDULED"
      },
      "createdAt": "2024-01-15T10:30:00.000Z",
      "updatedAt": "2024-01-15T10:30:00.000Z",
      "archived": false
    }
  ],
  "paging": {
    "next": {
      "after": "NTI1Cg%3D%3D"
    }
  }
}
```

</div>
</details>