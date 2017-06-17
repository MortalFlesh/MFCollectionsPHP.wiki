ICollection
===========

| Methods |
|---------|
| public static function **of**(`array` $array): `ICollection` |
| public function **contains**(`mixed` $value): `bool` |
| public function **clear**(): `void` |
| public function **isEmpty**(): `bool` |
| public function **toArray**(): `array` |
| public function **each**(`callable<Each>` $callback): `void` |
| public function **map**(`callable<Mapper>` $callback): `ICollection` |
| public function **filter**(`callable<Filter>` $callback): `ICollection` |
| public function **reduce**(`callable<Reducer>` $reducer, `mixed` $initialValue = null): `mixed` |

| Type | Callback |
|------|----------|
| type **Each** | (**value**: mixed, **index**: mixed): void |
| type **Mapper**       | (**value**: mixed, **index**: mixed): mixed |
| type **Filter**       | (**value**: mixed, **index**: mixed): bool |
| type **Reducer**      | (**total**: mixed, **value**: mixed, **index**: mixed, **collection**: CollectionInterface): mixed |
