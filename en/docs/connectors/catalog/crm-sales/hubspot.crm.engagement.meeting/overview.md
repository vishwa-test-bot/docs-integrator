---
connector: true
connector_name: "hubspot.crm.engagement.meeting"
title: "hubspot.crm.engagement.meeting"
description: "Overview of the ballerinax/hubspot.crm.engagement.meeting connector for WSO2 Integrator."
---

The HubSpot CRM Engagement Meeting connector enables integration with the [HubSpot Meetings API](https://developers.hubspot.com/docs/guides/api/crm/engagements/meetings), allowing you to create, retrieve, update, archive, and search meeting engagement records within HubSpot's AI-powered CRM platform. It supports both individual and batch operations and allows you to associate meetings with contacts and other CRM objects.

## Key Features

- Create and manage individual meeting engagement records with rich metadata (title, body, location, start/end time, outcome)
- Retrieve meetings by ID with support for selecting specific properties and property history
- Partially update existing meeting records without overwriting unspecified fields
- Archive (soft-delete) individual or batches of meetings
- Batch create, read, update, and upsert meetings for high-throughput workflows
- Search meetings using full-text queries, property filters, and sort orders
- Associate meetings with HubSpot CRM contacts and other objects
- Authenticate using OAuth 2.0 (refresh token grant) or a private app API key

## Actions

The `Client` provides a comprehensive set of operations for managing HubSpot meeting engagements, covering individual record CRUD, batch processing, and search.

| Client | Actions |
|--------|---------|
| `Client` | Create, retrieve, update, and archive individual meetings; batch create, read, update, archive, and upsert meetings; search and list meetings |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: Step-by-step instructions for creating a HubSpot developer account and app, configuring OAuth 2.0 scopes, and obtaining the credentials needed to authenticate with the Meetings API.

* **[Action Reference](action-reference.md)**: Full reference for all clients — operations, parameters, return types, and sample code.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [hubspot.crm.engagement.meeting Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-hubspot.crm.engagement.meeting)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.