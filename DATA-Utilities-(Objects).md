* [`mergeObjects`](#usage-mergeObjects) | [`pick`](#usage-pick) | [`omit`](#usage-omit)
* [`get`](#usage-obj-get) | [`set`](#usage-obj-set)
* [`find.key`](#usage-find-key) | [`find.value`](#usage-find-value) | [`find.at`](#usage-find-at) | [`find.first`](#usage-find-first) | [`find.last`](#usage-find-last)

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

---

## <a id="usage-find-at"></a>.find.at

**Description**
Returns the n-th entry of an object as a `[key, value]` pair. Supports negative indices to count from the end.

**Parameters**

* `obj` (Object): The object to search.
* `index` (Number): The 0-based index. Negative numbers count from the back.

**Returns**

* ([String, Any] | undefined): A tuple containing the key and value, or undefined.

**Example**

```javascript
const data = { a: 1, b: 2, c: 3 };
const entry = $.data.find.at(data, -1);
// Result: ['c', 3]

```

---

## <a id="usage-find-first"></a>.find.first

**Description**
Finds the **first** entry where the key or value matches the query.

**Parameters**

* `obj` (Object): The object to search.
* `query` (String|Number): The search term.
* `mode` (String, optional): Comparison mode: `'exact'`, `'contains'`, `'startsWith'`, `'endsWith'`. Default is `'exact'`.
* `searchBy` (String, optional): Search by `'key'` or `'value'`. Default is `'key'`.

**Returns**

* ([String, Any] | undefined): The first matching `[key, value]` pair.

**Example**

```javascript
const config = { admin_id: 10, user_id: 20 };
// Find first entry where key starts with 'user'
const match = $.data.find.first(config, 'user', 'startsWith', 'key');
// Result: ['user_id', 20]

```

---

## <a id="usage-find-last"></a>.find.last

**Description**
Finds the **last** entry where the key or value matches the query. Useful for prioritized overrides or ordered objects.

**Parameters**

* `obj` (Object): The object to search.
* `query` (String|Number): The search term.
* `mode` (String, optional): `'exact'`, `'contains'`, `'startsWith'`, `'endsWith'`. Default is `'exact'`.
* `searchBy` (String, optional): `'key'` or `'value'`. Default is `'key'`.

**Returns**

* ([String, Any] | undefined): The last matching `[key, value]` pair.

**Example**

```javascript
const files = { 'script.js': 1, 'style.css': 2, 'main.css': 3 };
// Find last entry where key ends with '.css'
const match = $.data.find.last(files, '.css', 'endsWith', 'key');
// Result: ['main.css', 3]

```

---

## <a id="usage-find-key"></a>.find.key

**Description**
Finds **all keys** in the object that match the query.

**Parameters**

* `obj` (Object): The object to search.
* `query` (String): The search term.
* `mode` (String, optional): `'exact'`, `'contains'`, `'startsWith'`, `'endsWith'`. Default is `'exact'`.

**Returns**

* (String[]): An array of matching keys.

**Example**

```javascript
const settings = { theme_dark: true, theme_light: false, lang: 'en' };
const themes = $.data.find.key(settings, 'theme_', 'startsWith');
// Result: ['theme_dark', 'theme_light']

```

---

## <a id="usage-find-value"></a>.find.value

**Description**
Finds **all values** in the object that match the query.

**Parameters**

* `obj` (Object): The object to search.
* `query` (String): The search term.
* `mode` (String, optional): `'exact'`, `'contains'`, `'startsWith'`, `'endsWith'`. Default is `'exact'`.

**Returns**

* (Any[]): An array of matching values.

**Example**

```javascript
const roles = { bob: 'admin', alice: 'editor', john: 'admin' };
const admins = $.data.find.value(roles, 'admin', 'exact');
// Result: ['admin', 'admin']

```