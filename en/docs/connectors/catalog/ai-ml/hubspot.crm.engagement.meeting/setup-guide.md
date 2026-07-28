---
connector: true
connector_name: "hubspot.crm.engagement.meeting"
title: "Setup Guide"
description: "How to set up and configure the ballerinax/hubspot.crm.engagement.meeting connector."
---

# Setup Guide

To use the HubSpot CRM Engagement Meeting connector, you need a HubSpot developer account, a HubSpot app with the appropriate OAuth scopes, and an access token obtained through the OAuth 2.0 authorization flow.

## Prerequisites

- A [HubSpot developer account](https://developers.hubspot.com/get-started)

## Create or Log In to a HubSpot Developer Account

If you already have a HubSpot developer account, log in at the [HubSpot developer portal](https://app.hubspot.com/). Otherwise, sign up for a free account at [developers.hubspot.com/get-started](https://developers.hubspot.com/get-started).

## Create a Developer Test Account (Optional)

You can create a developer test account to test your integration without affecting real HubSpot data.

1. Go to the **Test accounts** section from the left sidebar.

   ![HubSpot Developer Portal](/img/connectors/catalog/ai-ml/hubspot.crm.engagement.meeting/test-account.png)

2. Click **Create developer test account** in the top-right corner.

   ![Create Developer Test Account](/img/connectors/catalog/ai-ml/hubspot.crm.engagement.meeting/create-test-account.png)

3. Provide a name for the test account and click **Create**.

   ![Provide Test Account Name](/img/connectors/catalog/ai-ml/hubspot.crm.engagement.meeting/create-account.png)

4. The newly created account appears in the list of test accounts.

   ![Test Account Portal](/img/connectors/catalog/ai-ml/hubspot.crm.engagement.meeting/test-account-portal.png)

:::note
Developer test accounts are intended for development and testing only. Do not use them in production environments.
:::

## Create a HubSpot App

1. Navigate to the **Apps** section from the left sidebar, then click **Create app** in the top-right corner.

   ![Create App](/img/connectors/catalog/ai-ml/hubspot.crm.engagement.meeting/create-app.png)

2. Provide a public app name and description.

   ![App Name and Description](/img/connectors/catalog/ai-ml/hubspot.crm.engagement.meeting/app-name-desc.png)

## Configure Authentication and Scopes

1. Open the **Auth** tab of your app.

   ![Config Auth](/img/connectors/catalog/ai-ml/hubspot.crm.engagement.meeting/config-auth.png)

2. In the **Scopes** section, add the following scopes using **Add new scopes**:

   - `crm.objects.contacts.read`
   - `crm.objects.contacts.write`

   ![Add Scopes](/img/connectors/catalog/ai-ml/hubspot.crm.engagement.meeting/add-scopes.png)

3. In the **Redirect URL** section, add a redirect URL for your app (you can use `localhost` for testing). Then click **Create App**.

   ![Redirect URL](/img/connectors/catalog/ai-ml/hubspot.crm.engagement.meeting/redirect-url.png)

## Get the Client ID and Client Secret

On the **Auth** tab of your app, locate the **Client ID** and **Client Secret** values. Save these for use in the authorization flow.

![Client ID and Secret](/img/connectors/catalog/ai-ml/hubspot.crm.engagement.meeting/client-id-secret.png)

## Obtain an Access Token

1. Construct an authorization URL using the following format, substituting your values:

   ```
   https://app.hubspot.com/oauth/authorize?client_id=<YOUR_CLIENT_ID>&scope=<YOUR_SCOPES>&redirect_uri=<YOUR_REDIRECT_URI>
   ```

2. Open the URL in a browser and select your developer test account when prompted to install the app.

   ![HubSpot OAuth Consent Screen](/img/connectors/catalog/ai-ml/hubspot.crm.engagement.meeting/hubspot-oauth-consent-screen.png)

3. After authorization, a code is displayed in the browser. Copy it.

4. Exchange the code for an access token by running the following request. Replace the placeholder values with your credentials and the code from the previous step.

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

   The response contains your access token and refresh token:

   ```json
   {
     "token_type": "bearer",
     "refresh_token": "<Refresh Token>",
     "access_token": "<Access Token>",
     "expires_in": 1800
   }
   ```

5. Store the `client_id`, `client_secret`, and `refresh_token` securely — these are the credentials you will provide when initializing the connector.

## Next steps

- [Action Reference](action-reference.md) - Available operations