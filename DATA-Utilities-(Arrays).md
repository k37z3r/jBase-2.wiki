* [`chunk`](#usage-chunk) | [`mergeArray`](#usage-mergeArray) | [`add`](#usage-add)
* [`removeAt`](#usage-removeAt) | [`removeFirst`](#usage-removeFirst) | [`removeLast`](#usage-removeLast) | [`removeByMatch`](#usage-removeByMatch) | [`removeAll`](#usage-removeAll)
* [`findAt`](#usage-findAt) | [`findFirst`](#usage-findFirst) | [`findLast`](#usage-findLast) | [`findAll`](#usage-findAllData) | [`findByMatch`](#usage-findByMatch)

---

## <a id="usage-chunk"></a>.chunk

**Description**
Creates an array of elements split into groups the length of `size`. If the array can't be split evenly, the final chunk will be the remaining elements.

**Parameters**

* `array` (Array): The array to process.
* `size` (Number): The length of each chunk.

**Returns**

* (Array): The new array of chunks.

**Example**

```javascript
const data = [1, 2, 3, 4, 5, 6, 7];
const chunks = $.data.chunk(data, 3);
// Result: [[1, 2, 3], [4, 5, 6], [7]]

```

---

## <a id="usage-mergeArray"></a>.mergeArray

**Description**
Merges the contents of the source array into the target array. This usually modifies the target array in place or returns a new combined array (depending on implementation strategy).

**Parameters**

* `target` (Array): The array to receive elements.
* `source` (Array): The array providing elements.

**Returns**

* (Array): The merged array.

**Example**

```javascript
const a = [1, 2];
const b = [3, 4];
const result = $.data.mergeArray(a, b);
// Result: [1, 2, 3, 4]

```

---

## <a id="usage-add"></a>.add

**Description**
Adds an item to the end of the array. A wrapper for `push` but may include checks or return the array for chaining.

**Parameters**

* `array` (Array): The array to modify.
* `item` (Any): The element to add.

**Returns**

* (Array): The modified array.

**Example**

```javascript
const list = ['apple'];
$.data.add(list, 'banana');

```

---

## <a id="usage-removeAt"></a>.removeAt

**Description**
Removes the element at the specified index from the array.

**Parameters**

* `array` (Array): The array to modify.
* `index` (Number): The zero-based index of the element to remove.

**Returns**

* (Array): The modified array (or the removed element, depending on specific implementation).

**Example**

```javascript
const list = ['a', 'b', 'c'];
$.data.removeAt(list, 1); // Removes 'b'

```

---

## <a id="usage-removeFirst"></a>.removeFirst

**Description**
Removes the first element from the array.

**Parameters**

* `array` (Array): The array to modify.

**Returns**

* (Array): The modified array.

**Example**

```javascript
const list = [1, 2, 3];
$.data.removeFirst(list); // Result: [2, 3]

```

---

## <a id="usage-removeLast"></a>.removeLast

**Description**
Removes the last element from the array.

**Parameters**

* `array` (Array): The array to modify.

**Returns**

* (Array): The modified array.

**Example**

```javascript
const list = [1, 2, 3];
$.data.removeLast(list); // Result: [1, 2]

```

---

## <a id="usage-removeByMatch"></a>.removeByMatch

**Description**
Removes all elements from the array that match a specific condition (predicate).

**Parameters**

* `array` (Array): The array to modify.
* `predicate` (Function): A function invoked per iteration. It should return `true` for items to remove.

**Returns**

* (Array): The modified array.

**Example**

```javascript
const nums = [1, 5, 10, 15];
// Remove all numbers greater than 8
$.data.removeByMatch(nums, (n) => n > 8);
// Result: [1, 5]

```

---

## <a id="usage-removeAll"></a>.removeAll

**Description**
Removes all elements from the array, effectively emptying it.

**Parameters**

* `array` (Array): The array to clear.

**Returns**

* (Array): The empty array.

**Example**

```javascript
const list = ['a', 'b'];
$.data.removeAll(list);
// Result: []

```

---

### Retrieval & Search

---

## <a id="usage-findAt"></a>.findAt

**Description**
Retrieves the element at the specified index. Safe access method (may handle out-of-bounds gracefully).

**Parameters**

* `array` (Array): The array to search.
* `index` (Number): The index to retrieve.

**Returns**

* (Any): The element at the index, or `undefined`.

**Example**

```javascript
const item = $.data.findAt(myList, 2);

```

---

## <a id="usage-findFirst"></a>.findFirst

**Description**
Retrieves the very first element of the array.

**Parameters**

* `array` (Array): The array to search.

**Returns**

* (Any): The first element, or `undefined` if empty.

**Example**

```javascript
const first = $.data.findFirst(myList);

```

---

## <a id="usage-findLast"></a>.findLast

**Description**
Retrieves the very last element of the array.

**Parameters**

* `array` (Array): The array to search.

**Returns**

* (Any): The last element, or `undefined` if empty.

**Example**

```javascript
const last = $.data.findLast(myList);

```

---

## <a id="usage-findAll"></a>.findAll

**Description**
Returns a new array containing all elements that match the predicate. Equivalent to `Array.filter`.

**Parameters**

* `array` (Array): The array to search.
* `predicate` (Function): A function that returns true for items to include.

**Returns**

* (Array): A new array of matched elements.

**Example**

```javascript
const users = [{active: true}, {active: false}, {active: true}];
const activeUsers = $.data.findAll(users, user => user.active);

```

---

## <a id="usage-findByMatch"></a>.findByMatch

**Description**
Returns the first element that matches the predicate. Equivalent to `Array.find`.

**Parameters**

* `array` (Array): The array to search.
* `predicate` (Function): A function that returns true for the desired item.

**Returns**

* (Any): The found element or `undefined`.

**Example**

```javascript
const users = [{id: 1, name: 'John'}, {id: 2, name: 'Jane'}];
const jane = $.data.findByMatch(users, user => user.name === 'Jane');

```