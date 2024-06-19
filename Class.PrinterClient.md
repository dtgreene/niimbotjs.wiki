[niimbotjs](../wiki/Home) / PrinterClient

# Class: PrinterClient

## Constructors

### new PrinterClient()

> **new PrinterClient**(): [`PrinterClient`](../wiki/Class.PrinterClient)

#### Returns

[`PrinterClient`](../wiki/Class.PrinterClient)

## Properties

| Property | Modifier | Type | Default value |
| :------ | :------ | :------ | :------ |
| `packetBuffer` | `private` | `Buffer` | `null` |
| `serial` | `private` | [`SerialTransport`](../wiki/Class.SerialTransport) | `...` |

## Methods

### calibrateLabel()

> **calibrateLabel**(`label`): `Promise`\<[`Packet`](../wiki/Class.Packet)\>

#### Parameters

| Parameter | Type |
| :------ | :------ |
| `label` | [`LabelType`](../wiki/Enumeration.LabelType) |

#### Returns

`Promise`\<[`Packet`](../wiki/Class.Packet)\>

#### Source

[lib/printer.ts:321](https://github.com/dtgreene/niimbotjs/blob/b61f90767c05c1351fb72c62a01ca2dcbf83643c/src/lib/printer.ts#L321)

***

### close()

> **close**(): `void`

#### Returns

`void`

#### Source

[lib/printer.ts:54](https://github.com/dtgreene/niimbotjs/blob/b61f90767c05c1351fb72c62a01ca2dcbf83643c/src/lib/printer.ts#L54)

***

### endPagePrint()

> **endPagePrint**(): `Promise`\<[`Packet`](../wiki/Class.Packet)\>

#### Returns

`Promise`\<[`Packet`](../wiki/Class.Packet)\>

#### Source

[lib/printer.ts:302](https://github.com/dtgreene/niimbotjs/blob/b61f90767c05c1351fb72c62a01ca2dcbf83643c/src/lib/printer.ts#L302)

***

### endPrint()

> **endPrint**(): `Promise`\<[`Packet`](../wiki/Class.Packet)\>

#### Returns

`Promise`\<[`Packet`](../wiki/Class.Packet)\>

#### Source

[lib/printer.ts:296](https://github.com/dtgreene/niimbotjs/blob/b61f90767c05c1351fb72c62a01ca2dcbf83643c/src/lib/printer.ts#L296)

***

### getHeartBeat()

> **getHeartBeat**(`variant`): `Promise`\<`object`\>

#### Parameters

| Parameter | Type | Default value |
| :------ | :------ | :------ |
| `variant` | `1` \| `2` \| `3` \| `4` | `4` |

#### Returns

`Promise`\<`object`\>

| Member | Type |
| :------ | :------ |
| `doorOpen` | `boolean` |
| `hasPaper` | `boolean` |

#### Source

[lib/printer.ts:213](https://github.com/dtgreene/niimbotjs/blob/b61f90767c05c1351fb72c62a01ca2dcbf83643c/src/lib/printer.ts#L213)

***

### getInfo()

> **getInfo**(`key`): `Promise`\<`string` \| `number`\>

#### Parameters

| Parameter | Type |
| :------ | :------ |
| `key` | [`InfoCode`](../wiki/Enumeration.InfoCode) |

#### Returns

`Promise`\<`string` \| `number`\>

#### Source

[lib/printer.ts:191](https://github.com/dtgreene/niimbotjs/blob/b61f90767c05c1351fb72c62a01ca2dcbf83643c/src/lib/printer.ts#L191)

***

### getPrintStatus()

> **getPrintStatus**(): `Promise`\<`object`\>

#### Returns

`Promise`\<`object`\>

| Member | Type |
| :------ | :------ |
| `page` | `number` |
| `progress1` | `number` |
| `progress2` | `number` |

#### Source

[lib/printer.ts:178](https://github.com/dtgreene/niimbotjs/blob/b61f90767c05c1351fb72c62a01ca2dcbf83643c/src/lib/printer.ts#L178)

***

### getRFID()

> **getRFID**(): `Promise`\<`object`\>

#### Returns

`Promise`\<`object`\>

| Member | Type |
| :------ | :------ |
| `barcode` | `string` |
| `serial` | `string` |
| `totalLength` | `number` |
| `type` | `number` |
| `usedLength` | `number` |
| `uuid` | `string` |

#### Source

[lib/printer.ts:248](https://github.com/dtgreene/niimbotjs/blob/b61f90767c05c1351fb72c62a01ca2dcbf83643c/src/lib/printer.ts#L248)

***

### open()

> **open**(`path`?): `Promise`\<`void`\>

#### Parameters

| Parameter | Type |
| :------ | :------ |
| `path`? | `string` |

#### Returns

`Promise`\<`void`\>

#### Source

[lib/printer.ts:51](https://github.com/dtgreene/niimbotjs/blob/b61f90767c05c1351fb72c62a01ca2dcbf83643c/src/lib/printer.ts#L51)

***

### print()

> **print**(`sharpImage`, `__namedParameters`): `Promise`\<`void`\>

#### Parameters

| Parameter | Type |
| :------ | :------ |
| `sharpImage` | `Sharp` |
| `__namedParameters` | `object` |
| `__namedParameters.density` | `number` |

#### Returns

`Promise`\<`void`\>

#### Source

[lib/printer.ts:137](https://github.com/dtgreene/niimbotjs/blob/b61f90767c05c1351fb72c62a01ca2dcbf83643c/src/lib/printer.ts#L137)

***

### processChunk()

> `private` **processChunk**(): [`Packet`](../wiki/Class.Packet)[]

#### Returns

[`Packet`](../wiki/Class.Packet)[]

#### Source

[lib/printer.ts:108](https://github.com/dtgreene/niimbotjs/blob/b61f90767c05c1351fb72c62a01ca2dcbf83643c/src/lib/printer.ts#L108)

***

### receivePacket()

> `private` **receivePacket**(`responseCode`): `Promise`\<[`Packet`](../wiki/Class.Packet)\>

#### Parameters

| Parameter | Type |
| :------ | :------ |
| `responseCode` | `number` |

#### Returns

`Promise`\<[`Packet`](../wiki/Class.Packet)\>

#### Source

[lib/printer.ts:77](https://github.com/dtgreene/niimbotjs/blob/b61f90767c05c1351fb72c62a01ca2dcbf83643c/src/lib/printer.ts#L77)

***

### sendPacket()

> `private` **sendPacket**(`type`, `data`, `responseOffset`): `Promise`\<[`Packet`](../wiki/Class.Packet)\>

#### Parameters

| Parameter | Type | Default value |
| :------ | :------ | :------ |
| `type` | `number` | `undefined` |
| `data` | `number`[] \| `Buffer` | `undefined` |
| `responseOffset` | `number` | `1` |

#### Returns

`Promise`\<[`Packet`](../wiki/Class.Packet)\>

#### Source

[lib/printer.ts:57](https://github.com/dtgreene/niimbotjs/blob/b61f90767c05c1351fb72c62a01ca2dcbf83643c/src/lib/printer.ts#L57)

***

### setBluetoothSound()

> **setBluetoothSound**(`enabled`): `Promise`\<[`Packet`](../wiki/Class.Packet)\>

#### Parameters

| Parameter | Type |
| :------ | :------ |
| `enabled` | `boolean` |

#### Returns

`Promise`\<[`Packet`](../wiki/Class.Packet)\>

#### Source

[lib/printer.ts:317](https://github.com/dtgreene/niimbotjs/blob/b61f90767c05c1351fb72c62a01ca2dcbf83643c/src/lib/printer.ts#L317)

***

### setDimensions()

> **setDimensions**(`width`, `height`): `Promise`\<[`Packet`](../wiki/Class.Packet)\>

#### Parameters

| Parameter | Type |
| :------ | :------ |
| `width` | `number` |
| `height` | `number` |

#### Returns

`Promise`\<[`Packet`](../wiki/Class.Packet)\>

#### Source

[lib/printer.ts:305](https://github.com/dtgreene/niimbotjs/blob/b61f90767c05c1351fb72c62a01ca2dcbf83643c/src/lib/printer.ts#L305)

***

### setLabelDensity()

> **setLabelDensity**(`density`): `Promise`\<[`Packet`](../wiki/Class.Packet)\>

#### Parameters

| Parameter | Type |
| :------ | :------ |
| `density` | `number` |

#### Returns

`Promise`\<[`Packet`](../wiki/Class.Packet)\>

#### Source

[lib/printer.ts:286](https://github.com/dtgreene/niimbotjs/blob/b61f90767c05c1351fb72c62a01ca2dcbf83643c/src/lib/printer.ts#L286)

***

### setLabelType()

> **setLabelType**(`type`): `Promise`\<[`Packet`](../wiki/Class.Packet)\>

#### Parameters

| Parameter | Type |
| :------ | :------ |
| `type` | `number` |

#### Returns

`Promise`\<[`Packet`](../wiki/Class.Packet)\>

#### Source

[lib/printer.ts:282](https://github.com/dtgreene/niimbotjs/blob/b61f90767c05c1351fb72c62a01ca2dcbf83643c/src/lib/printer.ts#L282)

***

### setPowerSound()

> **setPowerSound**(`enabled`): `Promise`\<[`Packet`](../wiki/Class.Packet)\>

#### Parameters

| Parameter | Type |
| :------ | :------ |
| `enabled` | `boolean` |

#### Returns

`Promise`\<[`Packet`](../wiki/Class.Packet)\>

#### Source

[lib/printer.ts:313](https://github.com/dtgreene/niimbotjs/blob/b61f90767c05c1351fb72c62a01ca2dcbf83643c/src/lib/printer.ts#L313)

***

### startPagePrint()

> **startPagePrint**(): `Promise`\<[`Packet`](../wiki/Class.Packet)\>

#### Returns

`Promise`\<[`Packet`](../wiki/Class.Packet)\>

#### Source

[lib/printer.ts:299](https://github.com/dtgreene/niimbotjs/blob/b61f90767c05c1351fb72c62a01ca2dcbf83643c/src/lib/printer.ts#L299)

***

### startPrint()

> **startPrint**(): `Promise`\<[`Packet`](../wiki/Class.Packet)\>

#### Returns

`Promise`\<[`Packet`](../wiki/Class.Packet)\>

#### Source

[lib/printer.ts:293](https://github.com/dtgreene/niimbotjs/blob/b61f90767c05c1351fb72c62a01ca2dcbf83643c/src/lib/printer.ts#L293)
