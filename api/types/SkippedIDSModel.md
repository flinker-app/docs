# Type Alias: SkippedIDSModel

```ts
type SkippedIDSModel = {
  expectedSchemas: string[];
  modelId: string;
  name: string;
  schema: string;
};
```

A model left unchecked because its IFC schema falls outside the specification's supported versions.

## Properties

<a id="expectedschemas"></a>

### expectedSchemas

```ts
expectedSchemas: string[];
```

IFC versions listed in the IDS specification's ifcVersion attribute.

***

<a id="modelid"></a>

### modelId

```ts
modelId: string;
```

Model identifier in the current viewer session.

***

<a id="name"></a>

### name

```ts
name: string;
```

File name shown in the viewer.

***

<a id="schema"></a>

### schema

```ts
schema: string;
```

IFC schema reported by the model.
