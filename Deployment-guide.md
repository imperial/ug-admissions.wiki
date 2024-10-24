# Running locally
To begin, create a copy of `.env.template` called `.env.local` located at the root level of the project. 

To generate the Next Auth environment variable, run `npx auth secret` and copy the value produced into the environment variable `AUTH_SECRET`.

The other environment variables should be set as explained in the section Microsoft SSO.

## Through Docker compose
## Without Docker
1) Start a PostgreSQL database 
    - N.B. if using a Docker PostgresSQL database, make sure to stop the postgresql daemon to avoid clashing e.g. `brew services stop postgresql`
2) Update the `DATABASE_URL` environment variable in the `.env.local` file to point to your database
3) Run `npx prisma migrate reset`
4) Run `npm run dev`.
5) To view the database in a web view, run `npx prisma studio`.

# Microsoft SSO
Single Sign-ON (SSO) is done through the Microsoft Entra portal.
Instructions to set up an application are as follows:
1. Visit the [Microsoft Entra admin centre](https://entra.microsoft.com/#home) and move to tab Applications -> App registrations from the sidebar
2. Register a new app with _New registration_ from the toolbar. Choose an application name and set the account types to _Accounts in this organizational directory only_. Set up 3 redirect URIs with type _Web_ and the URLs `http://localhost:3000/api/auth/callback/microsoft-entra-id`, `https://localhost:3000/api/auth/callback/microsoft-entra-id` and `https://ug-admissions.impaas.uk/api/auth/callback/microsoft-entra-id`. The first two are for local running and the third is for production.
3. Confirm the details and copy over _Application (client) ID_ and _Directory (tenant) ID_ to the `MS_ENTRA_CLIENT_ID` and `MS_ENTRA_TENANT_ID` environment variables respectively in `.env.local`.
4. Visit the app's registration, navigate to _Certificates & secrets_  and click _New client secret_ on the toolbar. Enter any description and set the expiration to 6 months (NB: a new client secret must therefore be generated in 6 months). The Add button will then generate a secret which should be copied into the environment variable `MS_ENTRA_CLIENT_SECRET` in `.env.local`.

# GitHub set up
## Pipeline
The pipeline can be found [here](https://github.com/imperial/ug-admissions/blob/main/.github/workflows/ci.yml). The steps are as follows: type checking, style checking, linting, building + pushing image, deploying to impaas and applying migrations.

## Secrets
There are 2 repository actions secrets which must be set manually on GitHub.

`DATABASE_URL` allows migrations to be executed by a GitHub runner. It should have the exact same value as the identically named `DATABASE_URL` environment variable.

`TSURU_TOKEN` is for the pipeline to authenticate with impaas / tsuru. This must be obtained from impaas by someone with elevated permissions on impaas itself.

# Deploying to production: setting environment variables on impaas / tsuru 
If using impaas or tsuru as the means of deploying the application, some of the environment variables found in `.env.local` will need to be manually injected. 

## Getting started with impaas/tsuru
_Note that impaas is an alias for tsuru so either can be used_
1) Install impaas as described [here](https://github.com/impaas/docs/blob/main/config/USAGE.md#installing-impaas)
```
curl -fsSL "https://tsuru.io/get" | bash
echo "alias impaas='tsuru'" >> ~/.bashrc
source ~/.bashrc
```
2) Login: `impaas login`
3) Create a new team: `impaas team create <team_name>`
4) Add any members to the team as required: `impaas role-assign team-member <email_address> <team_name>`
5) Create a new app within that team: `impaas app create <app_name> --team <team_name>`
6) (optional) View information about the app with `impaas app info -a <app_name>` and verify it was created successfully

## Setting environment variables with impaas/tsuru
The command `tsuru env get -a <app_name>` displays all the set environment variables in the application `<app_name>`. The postgres and tsuru environment variables are automatically set and managed.

Any missing environment variables should be set with the command `tsuru env set <ENV_VAR_NAME>=<env_var_value> -a <app_name>`.
The variables which will need to be set are `MS_ENTRA_CLIENT_ID`, `MS_ENTRA_CLIENT_SECRET`, `MS_ENTRA_TENANT_ID`, `NEXTAUTH_URL`, `AUTH_TRUST_HOST`, `AUTH_SECRET` and `NEXT_PUBLIC_UGA_ADMINS`. The last environment variable is prefixed with `NEXT_PUBLIC_` because it must be available to the browser.

To view logs of the app running, execute the command `tsuru app log -a <app_name>`.