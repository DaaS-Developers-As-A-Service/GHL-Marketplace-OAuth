# GoHighLevel OAuth2 Code Exchange Script

This script is used as part of the OAuth2 authorization flow when integrating with the GoHighLevel (GHL) API.

It is intended to be placed on the **OAuth redirect/landing page** inside a GoHighLevel website using a **Custom HTML** block.

---

## What This Script Does

When GoHighLevel redirects back to your site after a user authorizes your app, it includes an authorization code in the URL:

```?code=AUTHORIZATION_CODE```


This script:

1. Reads the `code` parameter from the page URL
2. Sends that code to your backend server
3. Your server exchanges the code for:
   - an **access token**
   - a **refresh token**
4. Displays a success or failure message to the user

> ⚠️ Token exchange must always happen on the server.  
> This script only forwards the authorization code.

---

## Where This Script Is Used

- GoHighLevel Website Builder
- Custom HTML block
- OAuth redirect URI page

Example redirect URL:

```https://yourdomain.com/landing```


---

## How It Works (High Level)

1. User clicks “Connect GoHighLevel”
2. User authorizes your app
3. GoHighLevel redirects the user back to your site with `?code=`
4. This script runs automatically on page load
5. The code is POSTed to your server endpoint
6. Your server securely stores the tokens

---

## Required Backend Endpoint

You must have a server-side endpoint that accepts the authorization code and performs the token exchange.

Example (placeholder):

```POST https://YOUR_DOMAIN.com/ghl/oauth/exchange
Expected request body:

json
{
  "code": "AUTHORIZATION_CODE"
}

```
