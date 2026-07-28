---
connector: true
connector_name: "hubspot.crm.engagement.meeting"
title: "hubspot.crm.engagement.meeting"
description: "Overview of the ballerinax/hubspot.crm.engagement.meeting connector for WSO2 Integrator."
---

The `ballerinax/hubspot.crm.engagement.meeting` connector integrates with the HubSpot CRM v3 Meetings API, enabling Ballerina applications to create, manage, and search meeting engagement records within a HubSpot account. It supports both individual and batch operations, allowing efficient management of meeting data across contacts and other CRM objects. Authentication is handled via OAuth 2.0 or HubSpot private app API keys.

## Key Features

- Create, retrieve, update, and delete individual meeting engagements in HubSpot CRM
- Batch create, read, update, upsert, and archive meetings in a single API call
- Search meetings using flexible query filters and sorting options
- List all meetings with forward-paging support for large datasets
- Associate meetings with CRM contacts and other HubSpot objects
- Authenticate using OAuth 2.0 refresh token flow or private app API keys
- Full coverage of the HubSpot CRM v3 Meetings API endpoints

## Actions

The connector exposes a single `Client` that covers the full HubSpot CRM Meetings API surface, including individual record operations and high-throughput batch workflows.

| Client | Actions |
|--------|---------|
| `Client` | Meeting lifecycle management, Batch operations, Search and listing |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: Steps to create a HubSpot developer app and obtain the OAuth 2.0 credentials needed to authenticate the connector.

* **[Action Reference](action-reference.md)**: Full reference for all clients — operations, parameters, return types, and sample code.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [hubspot.crm.engagement.meeting Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-hubspot.crm.engagement.meeting)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.