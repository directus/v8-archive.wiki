The flow:

1. The application will redirect to the API on `/sso/<provider>`
2. The API redirects to the provider (e.g. GitHub/Facebook)
3. The user logs in on the providers website
4. Provider redirects back to the API
5. The API checks the authentication
6. The API redirects back to the application using the referral domain from the initial step 1 request
  The API adds the data to the query string. If it's an error, it's going to be in the `?error` parameter, if it's successful, it will add the token in the `token` parameter