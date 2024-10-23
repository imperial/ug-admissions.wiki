## Environment variables
To begin, create a copy of `.env.template` called `.env.local` located at the root level of the project.

### Microsoft SSO
Single Sign-ON (SSO) is done through the Microsoft Entra portal.
Instructions to set up an application are as follows:
1. Visit the [Microsoft Entra admin centre](https://entra.microsoft.com/#home) and move to tab Applications -> App registrations from the sidebar
2. Register a new app with _New registration_ from the toolbar. Choose an application name and set the account types to _Accounts in this organizational directory only_. Set the redirect URI to type _Web_ with URL http://localhost:3000/api/auth/callback/microsoft-entra-id.
3. Confirm the details and copy over _Application (client) ID_ and _Directory (tenant) ID_ to the `MS_ENTRA_CLIENT_ID` and `MS_ENTRA_TENANT_ID` environment variables respectively in `.env.local`.
4. Visit the app's registration, navigate to _Certificates & secrets_  and click _New client secret_ on the toolbar. Enter any description and set the expiration to 6 months (NB: a new client secret must therefore be generated in 6 months). The Add button will then generate a secret which should be copied into the environment variable `MS_ENTRA_CLIENT_SECRET` in `.env.local`.

### Setting variables on impaas / tsuru
If using impaas or tsuru as the means of deploying the application, some of the environment variables will need to be manually injected.
The command `tsuru env get -a <app_name>` displays all the set environment variables in the application `<app_name>`.
Any missing environment variables should be set with the command `tsuru env set <ENV_VAR_NAME>=<env_var_value> -a <app_name>`.

The variables which will need to be set are `MS_ENTRA_CLIENT_ID`, `MS_ENTRA_CLIENT_SECRET`, `MS_ENTRA_TENANT_ID`, `NEXTAUTH_URL`, `AUTH_SECRET`, `AUTH_TRUST_HOST` and `UGA_ADMINS`. The postgres and tsuru environment variables are automatically set and managed already.