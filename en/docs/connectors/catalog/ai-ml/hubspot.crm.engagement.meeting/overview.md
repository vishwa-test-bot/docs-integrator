---
connector: true
connector_name: "hubspot.crm.engagement.meeting"
title: "hubspot.crm.engagement.meeting"
description: "Overview of the ballerinax/hubspot.crm.engagement.meeting connector for WSO2 Integrator."
---

The `ballerinax/hubspot.crm.engagement.meeting` connector enables integration with the [HubSpot Meetings API](https://developers.hubspot.com/docs/guides/api/crm/engagements/meetings), allowing you to programmatically manage meeting engagements within the HubSpot CRM platform. It supports the full lifecycle of meeting records — from creation and retrieval through to update, deletion, and bulk batch operations — as well as associating meetings with contacts and other CRM objects.

## Key Features

- Create, retrieve, update, and archive individual meeting records in HubSpot CRM
- Perform batch create, read, update, upsert, and archive operations on multiple meetings at once
- Search meetings using flexible filter criteria and pagination
- Associate meetings with contacts and other HubSpot CRM objects
- Authenticate using OAuth 2.0 refresh token grant or a private-app API key
- Access meeting properties such as title, body, start/end time, location, outcome, and external URL

## Actions

The connector exposes a single client for interacting with the HubSpot Meetings API. Use it to manage individual meetings, run bulk batch operations, and search across meeting records.

| Client | Actions |
|--------|---------|
| `Client` | Create, Read, Update, Delete, Batch Create, Batch Read, Batch Update, Batch Upsert, Batch Archive, Search, List |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: How to create a HubSpot developer account and app, configure OAuth scopes, and obtain the credentials needed to authenticate the connector.

* **[Action Reference](action-reference.md)**: Full reference for all clients — operations, parameters, return types, and sample code.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [hubspot.crm.engagement.meeting Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-hubspot.crm.engagement.meeting)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.