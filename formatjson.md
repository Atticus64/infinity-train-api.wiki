# Docs for formatJson function

```ts
const formatJson: (ctx: Context, data: Data) => string | Data
```
* Format the json according to the pretty parameter in ctx

## Params
```ts
  @param ctx
```
* Context of request
```ts
  @param data
```
* Json to format

## Returns
```ts
  @return {Data | string}
```
* Json formatted 

Type Data - Represents data served in Infinity Train Api

```ts
type Data = Endpoints | Characters | Character | Easteregg | Season | Seasons
```