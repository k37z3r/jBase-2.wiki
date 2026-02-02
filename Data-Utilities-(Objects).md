* [`mergeObjects`](#usage-mergeObjects) | [`pick`](#usage-pick) | [`omit`](#usage-omit)
* [`get`](#usage-obj-get) | [`set`](#usage-obj-set)
* [`findKey`](#usage-findKey) | [`findValue`](#usage-findValue) | [`findAt`](#usage-obj-findAt)

---

## <a id="usage-mergeObjects"></a>.mergeObjects

**Description**
Recursively merges the properties of the source object into the target object (Deep Merge). Existing properties in the target will be overwritten by properties in the source if they have the same key.

**Parameters**

* `target` (Object): The object to receive properties.
* `source` (Object): The object providing properties.

**Returns**

* (Object): The modified target object (or a new merged object, depending on implementation).

**Example**

```javascript
const defaultSettings = { theme: 'dark', notifications: { email: true } };
const userSettings = { notifications: { email: false, sms: true } };

const final = $.data.mergeObjects(defaultSettings, userSettings);
/* Result:
{
    theme: 'dark',
    notifications: { email: false, sms: true }
}
*/

```

---

## <a id="usage-pick"></a>.pick

**Description**
Creates a new object composed of the picked object properties.

**Parameters**

* `object` (Object): The source object.
* `keys` (Array<String>): An array of property names to select.

**Returns**

* (Object): A new object containing only the selected properties.

**Example**

```javascript
const user = { id: 1, name: 'Alice', age: 25, role: 'admin' };
const publicProfile = $.data.pick(user, ['name', 'role']);
// Result: { name: 'Alice', role: 'admin' }

```

---

## <a id="usage-omit"></a>.omit

**Description**
Creates a new object composed of the object properties that are *not* omitted. The opposite of `pick`.

**Parameters**

* `object` (Object): The source object.
* `keys` (Array<String>): An array of property names to exclude.

**Returns**

* (Object): A new object without the specified properties.

**Example**

```javascript
const user = { id: 1, name: 'Alice', password: '123' };
const safeUser = $.data.omit(user, ['password']);
// Result: { id: 1, name: 'Alice' }

```

### Deep Access (Dot Notation)

---

## <a id="usage-get"></a>.get

**Description**
Retrieves the value at a nested path of an object using dot notation (e.g., `'user.address.city'`). Safe to use even if intermediate properties don't exist (returns undefined instead of throwing error).

**Parameters**

* `object` (Object): The object to query.
* `path` (String): The path of the property to get.
* `defaultValue` (Any, optional): The value returned if the resolved value is `undefined`.

**Returns**

* (Any): The resolved value.

**Example**

```javascript
const data = { user: { profile: { name: 'Bob' } } };
const name = $.data.get(data, 'user.profile.name'); // 'Bob'
const age = $.data.get(data, 'user.profile.age', 18); // 18 (default)

```

---

## <a id="usage-set"></a>.set

**Description**
Sets the value at a nested path of an object. If a portion of the path doesn't exist, it's created (usually as objects).

**Parameters**

* `object` (Object): The object to modify.
* `path` (String): The path of the property to set.
* `value` (Any): The value to set.

**Returns**

* (Object): The modified object.

**Example**

```javascript
const config = {};
$.data.set(config, 'database.host', 'localhost');
// Result: { database: { host: 'localhost' } }

```

### Search & Retrieval

---

## <a id="usage-findKey"></a>.findKey

**Description**
Iterates over the object's properties and returns the **key** of the first element that satisfies the predicate function.

**Parameters**

* `object` (Object): The object to search.
* `predicate` (Function): The function invoked per iteration `(value, key) => boolean`.

**Returns**

* (String|undefined): The key of the matched element, or `undefined`.

**Example**

```javascript
const users = {
    'u1': { active: false },
    'u2': { active: true }
};
const activeUserId = $.data.findKey(users, (user) => user.active === true);
// Result: 'u2'

```

---

## <a id="usage-findValue"></a>.findValue

**Description**
Iterates over the object's properties and returns the **value** of the first element that satisfies the predicate function.

**Parameters**

* `object` (Object): The object to search.
* `predicate` (Function): The function invoked per iteration `(value, key) => boolean`.

**Returns**

* (Any): The found value, or `undefined`.

**Example**

```javascript
const scores = { math: 80, english: 95, pe: 60 };
const topScore = $.data.findValue(scores, (score) => score > 90);
// Result: 95

```

---

## <a id="usage-findAt"></a>.findAt

**Description**
Retrieves the value at the specific numeric index based on the object's key-value order (equivalent to `Object.values(obj)[index]`).
*Note: While object key order is generally preserved in modern JS engines, it is not strictly guaranteed for non-integer keys in older environments.*

**Parameters**

* `object` (Object): The object to query.
* `index` (Number): The zero-based index.

**Returns**

* (Any): The value at that position.

**Example**

```javascript
const map = { a: 10, b: 20, c: 30 };
const secondVal = $.data.findAt(map, 1);
// Result: 20

```