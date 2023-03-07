# steam-robot

## Table of contents

### Classes

- [default](../wiki/default)

### Interfaces

- [Account](../wiki/Account)
- [Steam](../wiki/Steam)

### Type Aliases

- [Middleware](../wiki/Exports#middleware)

## Type Aliases

### Middleware

Ƭ **Middleware**<`T`\>: (`steam`: [`Steam`](../wiki/Steam), `account`: [`Account`](../wiki/Account)<`T`\>, `next`: () => `Promise`<`void`\>) => `Promise`<`void`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `Record`<`string`, `unknown`\> |

#### Type declaration

▸ (`steam`, `account`, `next`): `Promise`<`void`\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `steam` | [`Steam`](../wiki/Steam) |
| `account` | [`Account`](../wiki/Account)<`T`\> |
| `next` | () => `Promise`<`void`\> |

##### Returns

`Promise`<`void`\>

#### Defined in

[types/Middleware.ts:4](https://github.com/vladislav-puzyrev/steam-robot/blob/6af5b36/src/types/Middleware.ts#L4)
