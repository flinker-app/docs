# Type Alias: MicrosoftAuthOptions

```ts
type MicrosoftAuthOptions = {
  clientId: string;
  redirectUri?: string;
  tenantId?: string;
};
```

## Properties

<a id="clientid"></a>

### clientId

```ts
clientId: string;
```

Application (client) ID from the Microsoft Entra app registration.

***

<a id="redirecturi"></a>

### redirectUri?

```ts
optional redirectUri?: string;
```

Registered SPA redirect URL. Defaults to the viewer page URL.

***

<a id="tenantid"></a>

### tenantId?

```ts
optional tenantId?: string;
```

Tenant ID, domain, or supported tenant alias. Defaults to common.
