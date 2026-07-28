---
connector: true
connector_name: "hubspot.crm.engagement.meeting"
title: "Setup Guide"
description: "How to set up and configure the ballerinax/hubspot.crm.engagement.meeting connector."
---

# Setup Guide

To use the HubSpot CRM Engagement Meeting connector, you need a HubSpot developer account, a registered HubSpot app, and OAuth 2.0 credentials.

## Prerequisites

- A [HubSpot Developer Account](https://developers.hubspot.com/get-started)

## Create or Log In to a HubSpot Developer Account

If you already have a HubSpot developer account, log in at the [HubSpot developer portal](https://app.hubspot.com/).

If you do not have an account, sign up for a free developer account at [https://developers.hubspot.com/get-started](https://developers.hubspot.com/get-started).

## Create a Developer Test Account

Within app developer accounts, you can create a [developer test account](https://developers.hubspot.com/beta-docs/getting-started/account-types#developer-test-accounts) to test apps and integrations without affecting real HubSpot data.

:::note
Developer test accounts are for development and testing only. Do not use them in production.
:::

1. Go to the **Test accounts** section from the left sidebar.

   ![HubSpot Developer Portal](/img/connectors/catalog/crm-sales/hubspot.crm.engagement.meeting/test-account.png)

2. Click **Create developer test account** in the top right corner.

   ![HubSpot Developer Test Account](/img/connectors/catalog/crm-sales/hubspot.crm.engagement.meeting/create-test-account.png)

3. Provide a name for the test account and click **Create**.

   ![HubSpot Developer Test Account](/img/connectors/catalog/crm-sales/hubspot.crm.engagement.meeting/create-account.png)

4. The newly created test account appears in the list of test accounts.

   ![Test account portal](/img/connectors/catalog/crm-sales/hubspot.crm.engagement.meeting/test-account-portal.png)

## Create a HubSpot App

1. Navigate to the **Apps** section from the left sidebar and click **Create app** in the top right corner.

   ![Create app](/img/connectors/catalog/crm-sales/hubspot.crm.engagement.meeting/create-app.png)

2. Provide a public app name and description for your app.

   ![App name description](/img/connectors/catalog/crm-sales/hubspot.crm.engagement.meeting/app-name-desc.png)

## Configure App Authentication

1. Move to the **Auth** tab.

   ![Config auth](/img/connectors/catalog/crm-sales/hubspot.crm.engagement.meeting/config-auth.png)

2. In the **Scopes** section, add the following scopes using the **Add new scopes** button:
   - `crm.objects.contacts.read`
   - `crm.objects.contacts.write`

   ![add scopes](/img/connectors/catalog/crm-sales/hubspot.crm.engagement.meeting/add-scopes.png)

3. In the **Redirect URL** section, add the redirect URL for your app (you can use `localhost` for testing), then click **Create App**.

   ![redirect url](/img/connectors/catalog/crm-sales/hubspot.crm.engagement.meeting/redirect-url.png)

## Obtain Client ID and Client Secret

Navigate to the **Auth** tab of your app. Copy and securely store the **Client ID** and **Client Secret** values displayed there.

![client-id-secret](/img/connectors/catalog/crm-sales/hubspot.crm.engagement.meeting/client-id-secret.png)

## Complete the OAuth2 Authorization Flow

1. Construct an authorization URL in the following format and open it in a browser:

   ```
   https://app.hubspot.com/oauth/authorize?client_id=<YOUR_CLIENT_ID>&scope=<YOUR_SCOPES>&redirect_uri=<YOUR_REDIRECT_URI>
   ```

2. Select your developer test account to install the app when prompted.

   ![hubspot-oauth-consent-screen](/img/connectors/catalog/crm-sales/hubspot.crm.engagement.meeting/hubspot-oauth-consent-screen.png)

3. After authorization, a code is displayed in the browser. Copy this code.

4. Exchange the code for an access token by running the following curl command (replace placeholders with your values):

   **Linux/macOS:**
   ```bash
   curl --request POST \
     --url https://api.hubapi.com/oauth/v1/token \
     --header 'content-type: application/x-www-form-urlencoded' \
     --data 'grant_type=authorization_code&code=<CODE>&redirect_uri=<YOUR_REDIRECT_URI>&client_id=<YOUR_CLIENT_ID>&client_secret=<YOUR_CLIENT_SECRET>'
   ```

   **Windows:**
   ```bash
   curl --request POST ^
     --url https://api.hubapi.com/oauth/v1/token ^
     --header 'content-type: application/x-www-form-urlencoded' ^
     --data 'grant_type=authorization_code&code=<CODE>&redirect_uri=<YOUR_REDIRECT_URI>&client_id=<YOUR_CLIENT_ID>&client_secret=<YOUR_CLIENT_SECRET>'
   ```

   The response contains the `access_token` and `refresh_token`:

   ```json
   {
     "token_type": "bearer",
     "refresh_token": "<Refresh Token>",
     "access_token": "<Access Token>",
     "expires_in": 1800
   }
   ```

5. Store the `refresh_token` securely — it is used by the connector to obtain new access tokens automatically.

## Next steps

- [Action Reference](action-reference.md) - Available operations