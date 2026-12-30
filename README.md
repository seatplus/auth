> [!CAUTION]
> **End-of-life.** This branch is no longer maintained and receives no updates, including security fixes. Only the latest Seatplus 5.x release is supported.
> To install the current version, see https://seatplus.net/docs/installation.

# auth
handels authentication for web and eveapi

# Usage

## Add more scopes
By default the minimal scopes are requested for users. However one might add scopes to an existing user by adding
a query parameters stating comma separated which scopes should be add:
```
/eve/sso/{character_id?}/step_up?add_scopes=scope1,scope2
```
