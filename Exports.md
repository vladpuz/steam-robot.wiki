# steam-robot

## Table of contents

### Classes

- [default](../wiki/default)

### Interfaces

- [Account](../wiki/Account)
- [Steam](../wiki/Steam)

### Type Aliases

- [Middleware](../wiki/Exports#middleware)
- [Starter](../wiki/Exports#starter)

## Type Aliases

### Middleware

Ƭ **Middleware**<`AccountOptions`\>: (`steam`: [`Steam`](../wiki/Steam), `account`: [`Account`](../wiki/Account)<`AccountOptions`\>, `next`: () => `Promise`<`void`\>) => `Promise`<`void`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `AccountOptions` | `void` |

#### Type declaration

▸ (`steam`, `account`, `next`): `Promise`<`void`\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `steam` | [`Steam`](../wiki/Steam) |
| `account` | [`Account`](../wiki/Account)<`AccountOptions`\> |
| `next` | () => `Promise`<`void`\> |

##### Returns

`Promise`<`void`\>

#### Defined in

[types/Middleware.ts:4](https://github.com/vladislav-puzyrev/steam-robot/blob/f89deb7/src/types/Middleware.ts#L4)

___

### Starter

Ƭ **Starter**<`AccountOptions`\>: (`steam`: [`Steam`](../wiki/Steam), `account`: [`Account`](../wiki/Account)<`AccountOptions`\>) => `Promise`<`void`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `AccountOptions` | `void` |

#### Type declaration

▸ (`steam`, `account`): `Promise`<`void`\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `steam` | [`Steam`](../wiki/Steam) |
| `account` | [`Account`](../wiki/Account)<`AccountOptions`\> |

##### Returns

`Promise`<`void`\>

#### Defined in

[types/Starter.ts:4](https://github.com/vladislav-puzyrev/steam-robot/blob/f89deb7/src/types/Starter.ts#L4)
