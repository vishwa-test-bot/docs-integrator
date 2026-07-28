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
| [`Client`](#client) | Manage HubSpot CRM meeting engagements — create, retrieve, update, archive, batch operate, search, and associate meetings with other CRM objects. |

---

## Client

The `Client` connects to the HubSpot Meetings API to create, retrieve, update, archive, batch-process, and search meeting engagement records within HubSpot CRM.

### Configuration

**ConnectionConfig**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `auth` | <code>http:BearerTokenConfig&#124;OAuth2RefreshTokenGrantConfig&#124;ApiKeysConfig</code> | Required | Auth configurations needed when communicating with the HubSpot API endpoint |
| `httpVersion` | <code>http:HttpVersion</code> | <code>http:HTTP_2_0</code> | The HTTP version understood by the client |
| `http1Settings` | <code>http:ClientHttp1Settings</code> | <code>&#123;&#125;</code> | Configurations related to HTTP/1.x protocol |
| `http2Settings` | <code>http:ClientHttp2Settings</code> | <code>&#123;&#125;</code> | Configurations related to HTTP/2 protocol |
| `timeout` | <code>decimal</code> | <code>30</code> | The maximum time to wait (in seconds) for a response before closing the connection |
| `forwarded` | <code>string</code> | <code>"disable"</code> | The choice of setting `forwarded`/`x-forwarded` header |
| `followRedirects` | <code>http:FollowRedirects</code> | — | Configurations associated with redirection |
| `poolConfig` | <code>http:PoolConfiguration</code> | — | Configurations associated with request pooling |
| `cache` | <code>http:CacheConfig</code> | <code>&#123;&#125;</code> | HTTP caching related configurations |
| `compression` | <code>http:Compression</code> | <code>http:COMPRESSION_AUTO</code> | Specifies the way of handling the compression (`accept-encoding`) header |
| `circuitBreaker` | <code>http:CircuitBreakerConfig</code> | — | Configurations associated with the behaviour of the Circuit Breaker |
| `retryConfig` | <code>http:RetryConfig</code> | — | Configurations associated with retrying |
| `cookieConfig` | <code>http:CookieConfig</code> | — | Configurations associated with cookies |
| `responseLimits` | <code>http:ResponseLimitConfigs</code> | <code>&#123;&#125;</code> | Configurations associated with inbound response size limits |
| `secureSocket` | <code>http:ClientSecureSocket</code> | — | SSL/TLS-related options |
| `proxy` | <code>http:ProxyConfig</code> | — | Proxy server related options |
| `socketConfig` | <code>http:ClientSocketConfig</code> | <code>&#123;&#125;</code> | Provides settings related to client socket configuration |
| `validation` | <code>boolean</code> | <code>true</code> | Enables the inbound payload validation functionality provided by the constraint package |
| `laxDataBinding` | <code>boolean</code> | <code>true</code> | Enables relaxed data binding on the client side; `nil` values are treated as optional and absent fields as `nilable` types |

### Initializing the client

```ballerina
import ballerinax/hubspot.crm.engagement.meeting;

meeting:ConnectionConfig config = {
    auth: {
        clientId: "<client-id>",
        clientSecret: "<client-secret>",
        refreshToken: "<refresh-token>"
    }
};
meeting:Client client = check new (config);
```

### Operations

#### Record CRUD

<details>
<summary>Create a meeting</summary>

<div>

**Signature:** `post /`

Creates a new meeting engagement record in HubSpot CRM with the specified properties and optional associations to contacts or other CRM objects.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>SimplePublicObjectInputForCreate</code> | Yes | Meeting properties and associations for the new record |

**Returns:** `SimplePublicObject|error`

**Sample code:**

```ballerina
meeting:SimplePublicObjectInputForCreate payload = {
    properties: {
        "hs_timestamp": "2025-03-23T01:02:44.872Z",
        "hs_meeting_title": "Intro meeting",
        "hs_meeting_body": "The first meeting to discuss options",
        "hs_meeting_location": "Remote",
        "hs_meeting_start_time": "2021-03-23T01:02:44.872Z",
        "hs_meeting_end_time": "2021-03-23T01:52:44.872Z",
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
    "hs_meeting_start_time": "2021-03-23T01:02:44.872Z",
    "hs_meeting_end_time": "2021-03-23T01:52:44.872Z",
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

Retrieves a single meeting record from HubSpot CRM by its unique ID, optionally including specified properties, property history, and associated object IDs.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `meetingId` | <code>string</code> | Yes | The unique ID of the meeting to retrieve |
| `properties` | <code>string[]</code> | No | Properties to include in the response |
| `propertiesWithHistory` | <code>string[]</code> | No | Properties to return along with their history of previous values |
| `associations` | <code>string[]</code> | No | Object types to retrieve associated IDs for |
| `archived` | <code>boolean</code> | No | Whether to return only archived results (default: `false`) |
| `idProperty` | <code>string</code> | No | The name of a property whose values are unique for this object type |

**Returns:** `SimplePublicObjectWithAssociations|error`

**Sample code:**

```ballerina
meeting:SimplePublicObjectWithAssociations result = check client->/[meetingId]();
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
    "hs_meeting_start_time": "2021-03-23T01:02:44.872Z",
    "hs_meeting_end_time": "2021-03-23T01:52:44.872Z",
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

Performs a partial update of an existing meeting record, applying only the provided property values without affecting other existing properties.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `meetingId` | <code>string</code> | Yes | The unique ID of the meeting to update |
| `payload` | <code>SimplePublicObjectInput</code> | Yes | Map of property names and new values to apply |
| `idProperty` | <code>string</code> | No | The name of a property whose values are unique for this object type |

**Returns:** `SimplePublicObject|error`

**Sample code:**

```ballerina
meeting:SimplePublicObjectInput payload = {
    properties: {
        "hs_meeting_title": "Updated meeting title",
        "hs_timestamp": "2025-05-23T01:02:44.872Z"
    }
};
meeting:SimplePublicObject result = check client->/[meetingId].patch(payload);
```

**Sample response:**

```json
{
  "id": "12345",
  "properties": {
    "hs_timestamp": "2025-05-23T01:02:44.872Z",
    "hs_meeting_title": "Updated meeting title"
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

Archives (soft-deletes) a meeting record in HubSpot CRM by its unique ID. Archived records are hidden from standard views but can still be retrieved by setting `archived: true` on list or read operations.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `meetingId` | <code>string</code> | Yes | The unique ID of the meeting to archive |

**Returns:** `error?`

**Sample code:**

```ballerina
error? result = check client->/[meetingId].delete();
```

</div>
</details>

#### Batch Operations

<details>
<summary>Create a batch of meetings</summary>

<div>

**Signature:** `post /batch/create`

Creates multiple meeting records in a single request, each with its own set of properties and associations.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BatchInputSimplePublicObjectInputForCreate</code> | Yes | Array of meeting objects to create in batch |

**Returns:** `BatchResponseSimplePublicObject|BatchResponseSimplePublicObjectWithErrors|error`

**Sample code:**

```ballerina
meeting:BatchInputSimplePublicObjectInputForCreate payload = {
    inputs: [
        {
            properties: {
                "hs_meeting_title": "Batch meeting 1",
                "hs_timestamp": "2025-03-23T01:02:44.872Z",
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
        "hs_meeting_title": "Batch meeting 1",
        "hs_timestamp": "2025-03-23T01:02:44.872Z",
        "hs_meeting_outcome": "SCHEDULED"
      },
      "createdAt": "2025-03-23T01:02:44.872Z",
      "updatedAt": "2025-03-23T01:02:44.872Z",
      "archived": false
    }
  ],
  "startedAt": "2025-03-23T01:02:44.000Z",
  "completedAt": "2025-03-23T01:02:44.900Z"
}
```

</div>
</details>

<details>
<summary>Read a batch of meetings</summary>

<div>

**Signature:** `post /batch/read`

Retrieves multiple meeting records by their IDs in a single request, returning the specified properties for each record.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BatchReadInputSimplePublicObjectId</code> | Yes | List of meeting IDs and properties to retrieve |
| `archived` | <code>boolean</code> | No | Whether to return only archived results (default: `false`) |

**Returns:** `BatchResponseSimplePublicObject|BatchResponseSimplePublicObjectWithErrors|error`

**Sample code:**

```ballerina
meeting:BatchReadInputSimplePublicObjectId payload = {
    inputs: [{"id": "12345"}],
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
  "completedAt": "2025-03-23T01:02:44.900Z"
}
```

</div>
</details>

<details>
<summary>Update a batch of meetings</summary>

<div>

**Signature:** `post /batch/update`

Updates multiple existing meeting records in a single request, applying the specified property changes to each identified meeting.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BatchInputSimplePublicObjectBatchInput</code> | Yes | Array of meeting objects with IDs and properties to update |

**Returns:** `BatchResponseSimplePublicObject|BatchResponseSimplePublicObjectWithErrors|error`

**Sample code:**

```ballerina
meeting:BatchInputSimplePublicObjectBatchInput payload = {
    inputs: [
        {
            id: "12345",
            properties: {
                "hs_meeting_title": "Updated batch meeting",
                "hs_timestamp": "2025-05-23T01:02:44.872Z"
            }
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
        "hs_meeting_title": "Updated batch meeting",
        "hs_timestamp": "2025-05-23T01:02:44.872Z"
      },
      "createdAt": "2025-03-23T01:02:44.872Z",
      "updatedAt": "2025-05-23T01:02:44.872Z",
      "archived": false
    }
  ],
  "startedAt": "2025-05-23T01:02:44.000Z",
  "completedAt": "2025-05-23T01:02:44.900Z"
}
```

</div>
</details>

<details>
<summary>Upsert a batch of meetings</summary>

<div>

**Signature:** `post /batch/upsert`

Creates or updates multiple meeting records in a single request based on a specified identifier property. If a matching record exists it is updated; otherwise a new record is created.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BatchInputSimplePublicObjectBatchInputUpsert</code> | Yes | Array of meeting objects to create or update |

**Returns:** `BatchResponseSimplePublicUpsertObject|BatchResponseSimplePublicUpsertObjectWithErrors|error`

**Sample code:**

```ballerina
meeting:BatchInputSimplePublicObjectBatchInputUpsert payload = {
    inputs: [
        {
            id: "12345",
            properties: {
                "hs_meeting_title": "Upserted meeting",
                "hs_timestamp": "2025-03-23T01:02:44.872Z"
            }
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
        "hs_meeting_title": "Upserted meeting",
        "hs_timestamp": "2025-03-23T01:02:44.872Z"
      },
      "new": false,
      "createdAt": "2025-03-23T01:02:44.872Z",
      "updatedAt": "2025-03-23T01:02:44.872Z",
      "archived": false
    }
  ],
  "startedAt": "2025-03-23T01:02:44.000Z",
  "completedAt": "2025-03-23T01:02:44.900Z"
}
```

</div>
</details>

<details>
<summary>Archive a batch of meetings by ID</summary>

<div>

**Signature:** `post /batch/archive`

Archives multiple meeting records in a single request by their IDs. Archived records are hidden from standard views but remain retrievable using the `archived` flag.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BatchInputSimplePublicObjectId</code> | Yes | List of meeting IDs to archive |

**Returns:** `error?`

**Sample code:**

```ballerina
meeting:BatchInputSimplePublicObjectId payload = {
    inputs: [{"id": "12345"}]
};
error? result = check client->/batch/archive.post(payload);
```

</div>
</details>

#### Query Operations

<details>
<summary>List a page of meetings</summary>

<div>

**Signature:** `get /`

Retrieves a paginated list of meeting records with optional filtering by properties and support for cursor-based forward pagination.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `limit` | <code>int:Signed32</code> | No | Maximum number of results to display per page (default: `10`) |
| `after` | <code>string</code> | No | Paging cursor token of the last successfully read resource to retrieve the next page |
| `properties` | <code>string[]</code> | No | Properties to include in the response |
| `propertiesWithHistory` | <code>string[]</code> | No | Properties to return along with their history of previous values |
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
        "hs_timestamp": "2025-03-23T01:02:44.872Z",
        "hs_meeting_title": "Intro meeting",
        "hs_meeting_outcome": "SCHEDULED"
      },
      "associations": {},
      "createdAt": "2025-03-23T01:02:44.872Z",
      "updatedAt": "2025-03-23T01:02:44.872Z",
      "archived": false
    }
  ],
  "paging": {
    "next": {
      "after": "MTI=",
      "link": "https://api.hubapi.com/crm/v3/objects/meetings?after=MTI="
    }
  }
}
```

</div>
</details>

<details>
<summary>Search for meetings</summary>

<div>

**Signature:** `post /search`

Searches HubSpot CRM for meetings matching the specified filter criteria, with support for sorting, property selection, and cursor-based pagination.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>PublicObjectSearchRequest</code> | Yes | Search criteria including filter groups, sort fields, pagination, and properties to return |

**Returns:** `CollectionResponseWithTotalSimplePublicObjectForwardPaging|error`

**Sample code:**

```ballerina
meeting:PublicObjectSearchRequest payload = {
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
    properties: ["hs_meeting_title", "hs_meeting_outcome", "hs_timestamp"],
    'limit: 10
};
meeting:CollectionResponseWithTotalSimplePublicObjectForwardPaging result = check client->/search.post(payload);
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
        "hs_meeting_outcome": "SCHEDULED",
        "hs_timestamp": "2025-03-23T01:02:44.872Z"
      },
      "createdAt": "2025-03-23T01:02:44.872Z",
      "updatedAt": "2025-03-23T01:02:44.872Z",
      "archived": false
    }
  ],
  "paging": {
    "next": {
      "after": "MTI=",
      "link": "https://api.hubapi.com/crm/v3/objects/meetings/search?after=MTI="
    }
  }
}
```

</div>
</details>