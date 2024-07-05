## Context

Currently, we provide a simple authentication, with OAuth2 provider, to access the QGIS server. 
We also have some specific implementation for DuoWeb and LDAP.
All of that became complex and can have some security issues.

## Goal

Provide a possibility to use OpenID Connect from an external authentication provider.

## Requirements

It should work with:
- In the ngeo application.
- It shouldn't be an issue for the new GeoGirafe application.
- With the admin interface.
- With QGIS desktop.

## Implementation

On the ngeo authentication component, we will have a link to do the login.

With this link, we will be redirected to the external authentication provider (IAM), where we will have to login.

On the callback, we will check the token an be redirected to the ngeo application with a token.

This will be nearly the same for the admin interface with the simple login.

We probably still have a login session based on cookie.

The IAM will provide:
- Username
- E-mail

At the first login, a user will be created in the database with the username provided by the IAM.

The user is manage by the IAM therer we will non manage (and hide in the admin interface) the password, the expiry, the deactivation,
In the admin interface, we will manage authorization item such as:
- the `settings_role`.
- the `roles`.

The most usual IAM provider provides only the Usename an the e-mails fields in the token.
Therfore we needes to have a user in the database to provide the roles.
the expiry of the use is the reponsability of the IAM.

Then the Tocken is expired we should use the refresh tokin on the IAM to get a new one, by the way the `token` and the `refresh_token` will be stored in the browser cookie.

The logout will only logout of GeoMapFish (not on the IAM).

## OpenID Connect reference server

We will use [Zitadel](https://zitadel.com/) as a reference server to test the implementation.

This is an Open Source IAM, that provides OpenID Connect, and will be much simpler to use than [Keycloak](https://www.keycloak.org/).

Note: He didn't provide DuoWeb, but he provides password less login.

## Final note

We have many actors that interested in this feature, then the specification can change a little bit.
