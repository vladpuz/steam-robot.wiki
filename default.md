# Class: default<AccountOptions\>

## Type parameters

| Name | Type |
| :------ | :------ |
| `AccountOptions` | `void` |

## Table of contents

### Constructors

- [constructor](../wiki/default#constructor)

### Methods

- [start](../wiki/default#start)
- [use](../wiki/default#use)

## Constructors

### constructor

• **new default**<`AccountOptions`\>(`account`)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `AccountOptions` | `void` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `account` | [`Account`](../wiki/Account)<`AccountOptions`\> |

#### Defined in

[SteamRobot.ts:15](https://github.com/vladislav-puzyrev/steam-robot/blob/4bf90fa/src/SteamRobot.ts#L15)

## Methods

### start

▸ **start**(`interval`, `starter?`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `interval` | `number` |
| `starter?` | ``null`` \| [`Starter`](../wiki/Exports#starter)<`AccountOptions`\> |

#### Returns

`Promise`<`void`\>

#### Defined in

[SteamRobot.ts:23](https://github.com/vladislav-puzyrev/steam-robot/blob/4bf90fa/src/SteamRobot.ts#L23)

___

### use

▸ **use**(`middleware`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `middleware` | [`Middleware`](../wiki/Exports#middleware)<`AccountOptions`\> |

#### Returns

`void`

#### Defined in

[SteamRobot.ts:19](https://github.com/vladislav-puzyrev/steam-robot/blob/4bf90fa/src/SteamRobot.ts#L19)
