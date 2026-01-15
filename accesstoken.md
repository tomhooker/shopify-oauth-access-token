Create app in dev dashboard - dev.shopify.com/dashboard/

Create your scopes - Admin API - Choose permissions carefully

Open up webhook.site = Copy the webhook URL - Keep it handy 

Put URL in redirect URLS area of your app
Press release and name the version of the app

Now click on to 'version1'
    - You can get the scopes you set, and url you set

Go to app settings to get the client_id and secret

Build out your authorization URL (replace STORE, SCOPE, REDIRECT_URI, CLIENT_ID)

 [https://STORE.myshopify.com/admin/oauth/authorize?client_id=CLIENT_ID&scope=SCOPE&redirect_uri=REDIRECT_URI]

Enter the url into another tab and Install the app on your shopify store

Code will then get sent to webhook.site

Copy the code

Use the client_id, secret and code below

curl -X POST https://STORE.myshopify.com/admin/oauth/access_token \
    -d "client_id=CLIENT_ID" \
    -d "client_secret=SECRET" \
    -d "code=CODE"

Enter the reuqest in your terminal to get the access token back.

Test:

curl -X POST \
https://STORE.myshopify.com/admin/api/2026-01/graphql.json \
-H 'Content-Type: application/json' \
-H 'X-Shopify-Access-Token: {access_token}' \
-d '{
"query": "query GetProducts { products(first: 10) { nodes { id title } } }"
}'