# Class: default<T\>

## Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `Record`<`string`, `unknown`\> |

## Table of contents

### Constructors

- [constructor](../wiki/default#constructor)

### Methods

- [start](../wiki/default#start)
- [stop](../wiki/default#stop)
- [use](../wiki/default#use)

## Constructors

### constructor

• **new default**<`T`\>(`account`)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `Record`<`string`, `unknown`\> |

#### Parameters

| Name | Type |
| :------ | :------ |
| `account` | [`Account`](../wiki/Account)<`T`\> |

#### Defined in

[SteamRobot.ts:18](https://github.com/vladislav-puzyrev/steam-robot/blob/6af5b36/src/SteamRobot.ts#L18)

## Methods

### start

▸ **start**(`delay?`): `Promise`<[`Steam`](../wiki/Steam)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `delay?` | ``null`` \| `number` |

#### Returns

`Promise`<[`Steam`](../wiki/Steam)\>

#### Defined in

[SteamRobot.ts:26](https://github.com/vladislav-puzyrev/steam-robot/blob/6af5b36/src/SteamRobot.ts#L26)

___

### stop

▸ **stop**(): `void`

#### Returns

`void`

#### Defined in

[SteamRobot.ts:123](https://github.com/vladislav-puzyrev/steam-robot/blob/6af5b36/src/SteamRobot.ts#L123)

___

### use

▸ **use**(`middleware`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `middleware` | [`Middleware`](../wiki/Exports#middleware)<`T`\> |

#### Returns

`void`

#### Defined in

[SteamRobot.ts:22](https://github.com/vladislav-puzyrev/steam-robot/blob/6af5b36/src/SteamRobot.ts#L22)
