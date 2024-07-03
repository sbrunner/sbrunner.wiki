## Context

Currently we provide a simple authentication, with OAuth2 provider, to access the QGIS server. 
We also have some specific implementation for DuoWeb and LDAP.
All of that became complex and can have some secuity issues.

## Goal

Provide a possibility to use OpenID Connect from an external authentication provider.

## Requirements

It should work with:
- In the ngeo application.
- It shouldn't not be an issue for the new GeoGirafe application.
- With the admin interface.
- With QGIS desktop.

## Implementation

On the ngeo authentication component we will have a link to do the login.

With this link we will be redirected to the external authentication provider (IAM), where we will have to login.

On the callback we will be redirected to the the ngeo application.

This will be nearly the same for the admin interface with the simple login.

We probably steal have a login session based on cookie.

The IAM will provide:
- Username
- Email
- roles (used only for the admin interface)

At the first login a user will be create in the database with the username and email provided by the IAM.

In the admin interface have a simplified version of the user:
- `username` as read only.
- the `settings_role`.
- the `roles`.

One reason to have a simplified version of the user in the database instead of having a user created on the bly is to have a wider compatibility with the OpenID Connect providers.

## OpenID Connect reference server

We will use [Zitadel](https://zitadel.com/) as reference server to test the implementation.

This is a OpenSource IAM, that provide OpenID Connect, and will be much simpler to use than [Keycloak](https://www.keycloak.org/).

Note: He didn't provide DuoWeb, but he provide password less login.

## Final note

We have many actors that interested in this feature then the specification can change a little bit.
