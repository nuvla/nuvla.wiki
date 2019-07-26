## Resources

The resources necessary to support user registration and user authentication via external sources have been ported from SlipStream to Nuvla. The resources include:

 - Configuration resources (and templates) to allow for private keys/values to be provided by the administrator for certain authentication servers. 
 - Session resources (and templates) to support logins.
 - User resources (and templates) to support registration.
 - Callback resources to allow sessions/users to be created after passing through the workflows that include the external authentication servers.

The authentication methods supported are: GitHub (OAuth), OpenID Connect (OIDC), MITREid (variant of OIDC), and MITREid token (which uses a OIDC token directly for login). The OIDC resources work with the SixSq Keycloak server. The HBP (MOOC) uses its own MITREid server. 

## Configuration

Generally, to configure a nuvla server to support a given authentication server, you do the following:

 1. Configure your authentication server to support your nuvla service as a client.
 1. Create the associated "configuration" resource from the appropriate template.
 1. Create a session-template resource to allow for logins with the external authentication server.
 1. Create a user-template resource to allow for user registration with the external authentication server. 

As in the past for HNSciCloud, you can have multiple organizations using the same server. On nuvla, this appears as a group of resources which share a [method, instance] pair. The method describes the protocol and the instance is defined by the administrator. For HNSciCloud the [method, instance] pairs looked like: ["oidc", "sixsq"], ["oidc", "cern"], etc.

### GitHub Example

Configuration:

```json
{
  "id": "configuration/session-github-github-nuvla-io",
  "resource-type": "configuration",
  "service": "session-github",
  "client-id": "xxxyyyzzzd0fee00fb36",
  "instance": "github-nuvla-io",
  "client-secret": "xxxyyyzzz7cefe439e7969d4344da19b950a1",
  "acl": {
    "owners": [
      "group/nuvla-admin"
    ]
  }
}
```

Session Template:

```json
{
  "id": "session-template/github-github-nuvla-io",
  "resource-type": "session-template",
  "name": "Login with GitHub",
  "description": "GitHub Authentication Using the Nuvla Test Application",
  "instance": "github-nuvla-io",
  "method": "github",
  "group": "GitHub",
  "icon": "github",
  "hidden": false,
  "order": 1,
  "acl": {
    "view-data": [
      "group/nuvla-anon"
    ],
    "view-meta": [
      "group/nuvla-anon"
    ],
    "owners": [
      "group/nuvla-admin"
    ]
  }
}
```

User Template:

```json
{
  "id": "user-template/github-nuvla-io",
  "resource-type": "user-template",
  "name": "GitHub Registration",
  "description": "Creates a new user through  GitHub registration",
  "instance": "github-nuvla-io",
  "method": "github",
  "group": "GitHub",
  "icon": "github",
  "hidden": false,
  "order": 1,
  "acl": {
    "view-data": [
      "group/nuvla-anon"
    ],
    "view-meta": [
      "group/nuvla-anon"
    ],
    "owners": [
      "group/nuvla-admin"
    ]
  }
}
```

### OIDC Example

Configuration:

```json
{
  "id": "configuration/session-oidc-sixsq",
  "resource-type": "configuration",
  "service": "session-oidc",
  "instance": "sixsq",
  "client-id": "ym...",
  "public-key": "MII...",
  "token-url": "https://fed-id.nuv.la/auth/realms/SixSq/protocol/openid-connect/token",
  "authorize-url": "https://fed-id.nuv.la/auth/realms/SixSq/protocol/openid-connect/auth",
  "template": {
    "href": "configuration-template/session-oidc"
  },
  "acl": {
    "owners": [
      "group/nuvla-admin"
    ]
  }
}
```

Session Template:

```json
{
  "id": "session-template/oidc-sixsq",
  "resource-type": "session-template",
  "name": "SixSq Realm",
  "description": "OIDC authentication for SixSq realm via eduGAIN or Elixir AAI",
  "instance": "sixsq",
  "method": "oidc",
  "group": "SixSq (Keycloak)",
  "icon": "flask",
  "hidden": false,
  "order": 3,
  "acl": {
    "view-data": [
      "group/nuvla-anon"
    ],
    "view-meta": [
      "group/nuvla-anon"
    ],
    "owners": [
      "group/nuvla-admin"
    ]
  }
}
```

User Template:

```json
{
  "id": "user-template/sixsq",
  "resource-type": "user-template",
  "name": "SixSq Realm",
  "description": "Creates a new user through OIDC registration",
  "instance": "sixsq",
  "method": "oidc",
  "group": "SixSq (Keycloak)",
  "icon": "flask",
  "hidden": false,
  "order": 3,
  "acl": {
    "view-data": [
      "group/nuvla-anon"
    ],
    "view-meta": [
      "group/nuvla-anon"
    ],
    "owners": [
      "group/nuvla-admin"
    ]
  }
}
```

## Testing

### GitHub

`register-github.json`: 

```json
{
    "template": {
        "href": "user-template/github-nuvla-io"
    }
}
```

To register with the server:

```sh
curl -i -k -H content-type:application/json -d @register-github.json https://89.145.166.65/api/user
```

Copy the redirect URL in the response and paste this into a browser.  Then follow the workflow.  It should end with a user being created.

`login-github.json`:

```json
{
    "template": {
        "href": "session-template/github-github-nuvla-io"
    }
}
```

To login to the server, 

```sh
curl -i -k -H content-type:application/json -d @login-github.json https://89.145.166.65/api/session
```

Copy the redirect URL in the response and paste this into a browser.  Then follow the workflow.  It should end with a session being created. You can verify this by visiting the UI with the same browser.

### OIDC

For OIDC, the process is the same as for GitHub. Just change the names of the files. 

`register-oidc.json`:

```json
{
    "template": {
        "href": "user-template/sixsq"
    }
}
```

`login-oidc.json`:

```json
{
    "template": {
        "href": "session-template/oidc-sixsq"
    }
}
```
## Status

The OIDC and GitHub cases have been tested and are known to work in the master branch of nuvla. The MITREid code should work, but required interaction with HBP for configuration of their server. The UI does not yet support these methods for user registration or login. 
