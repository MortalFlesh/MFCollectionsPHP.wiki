```php
interface IMap extends \MF\Collection\IMap, ICollection
```

| Methods |
|---------|
| **ICollection** |
| public static function **of**(`array` $array): `Mutable\IMap` |
| public function **contains**(`mixed` $value): `bool` |
| public function **clear**(): `void` |
| public function **isEmpty**(): `bool` |
| public function **toArray**(): `array` |
| public function **each**(`callable<Each>` $callback): `void` |
| public function **map**(`callable<Mapper>` $callback): `Mutable\IMap` |
| public function **filter**(`callable<Filter>` $callback): `Mutable\IMap` |
| public function **reduce**(`callable<Reducer>` $reducer, `mixed` $initialValue = _null_): `mixed` |
| **IMap** |
| public function **containsKey**(`mixed` $key): `bool` |
| public function **find**(`mixed` $value): `mixed OR false` |
| public function **get**(`mixed` $key): `mixed` |
| public function **set**(`mixed` $key, mixed $value): `mixed` |
| public function **remove**(`mixed` $key): `void` |
| public function **keys**(): `Mutable\IList` |
| public function **values**(`):` `Mutable\IList` |
| **IMap** |
| public function **asImmutable**(): `Immutable\IMap` |

| Type | Callback |
|------|----------|
| type **Each**     | (`mixed` $value, `mixed` $index): `void`  |
| type **Mapper**   | (`mixed` $value, `mixed` $index): `mixed` |
| type **Filter**   | (`mixed` $value, `mixed` $index): `bool`  |
| type **Reducer**  | (`mixed` $total, `mixed` $value, `mixed` $index, `Mutable\IMap` $collection): `mixed` |
