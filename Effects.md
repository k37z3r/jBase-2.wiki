* [`fadeIn`](#usage-fadeIn) | [`fadeOut`](#usage-fadeOut) | [`fadeToggle`](#usage-fadeToggle)
* [`slideIn`](#usage-slideIn) | [`slideOut`](#usage-slideOut) | [`slideToggle`](#usage-slideToggle)
* [`slideDown`](#usage-slideDown) | [`slideUp`](#usage-slideUp) | [`slideToggleBox`](#usage-slideToggleBox)

---

## <a id="usage-fadeIn"></a>.fadeIn

**Description**
Display the matched elements by fading them to opaque (opacity: 1).

**Parameters**

* `duration` (Number, optional): A number determining how long the animation will run (in milliseconds). Default is usually 400.
* `callback` (Function, optional): A function to call once the animation is complete.

**Returns**

* (jBase): Current instance.

**Example**

```javascript
// Fade in all hidden paragraphs over 600ms
$('p.hidden').fadeIn(600, function() {
    console.log('Animation complete.');
});

```

---

## <a id="usage-fadeOut"></a>.fadeOut

**Description**
Hide the matched elements by fading them to transparent (opacity: 0). Once complete, the display property is often set to 'none'.

**Parameters**

* `duration` (Number, optional): Duration in milliseconds.
* `callback` (Function, optional): A function to call once the animation is complete.

**Returns**

* (jBase): Current instance.

**Example**

```javascript
$('.alert-box').fadeOut(300);

```

---

## <a id="usage-fadeToggle"></a>.fadeToggle

**Description**
Display or hide the matched elements by animating their opacity.

**Parameters**

* `duration` (Number, optional): Duration in milliseconds.
* `callback` (Function, optional): A function to call once the animation is complete.

**Returns**

* (jBase): Current instance.

**Example**

```javascript
// Toggle visibility on click
$('#toggle-btn').click(() => {
    $('.content').fadeToggle();
});

```

---

## <a id="usage-slideIn"></a>.slideIn

**Description**
Displays the matched elements with a sliding motion (usually from left to right or by expanding width).

**Parameters**

* `duration` (Number, optional): Duration in milliseconds.
* `callback` (Function, optional): A function to call once the animation is complete.

**Returns**

* (jBase): Current instance.

**Example**

```javascript
$('#sidebar').slideIn(400);

```

---

## <a id="usage-slideOut"></a>.slideOut

**Description**
Hides the matched elements with a sliding motion (usually collapsing width or moving off-canvas).

**Parameters**

* `duration` (Number, optional): Duration in milliseconds.
* `callback` (Function, optional): A function to call once the animation is complete.

**Returns**

* (jBase): Current instance.

**Example**

```javascript
$('#sidebar').slideOut(400);

```

---

## <a id="usage-slideToggle"></a>.slideToggle

**Description**
Display or hide the matched elements with a horizontal sliding motion.

**Parameters**

* `duration` (Number, optional): Duration in milliseconds.
* `callback` (Function, optional): A function to call once the animation is complete.

**Returns**

* (jBase): Current instance.

**Example**

```javascript
$('.drawer').slideToggle();

```

---

## <a id="usage-slideDown"></a>.slideDown

**Description**
Display the matched elements with a sliding motion (expanding height downwards).

**Parameters**

* `duration` (Number, optional): Duration in milliseconds.
* `callback` (Function, optional): A function to call once the animation is complete.

**Returns**

* (jBase): Current instance.

**Example**

```javascript
// Reveal a dropdown menu
$('.dropdown-menu').slideDown(200);

```

---

## <a id="usage-slideUp"></a>.slideUp

**Description**
Hide the matched elements with a sliding motion (collapsing height upwards).

**Parameters**

* `duration` (Number, optional): Duration in milliseconds.
* `callback` (Function, optional): A function to call once the animation is complete.

**Returns**

* (jBase): Current instance.

**Example**

```javascript
$('.dropdown-menu').slideUp(200);

```

---

## <a id="usage-slideToggleBox"></a>.slideToggleBox

**Description**
Display or hide the matched elements with a vertical sliding motion. Ideal for accordions or collapsible boxes.

**Parameters**

* `duration` (Number, optional): Duration in milliseconds.
* `callback` (Function, optional): A function to call once the animation is complete.

**Returns**

* (jBase): Current instance.

**Example**

```javascript
$('.accordion-header').click(function() {
    // Slide toggle the next element (the body)
    $(this).next().slideToggleBox(300);
});

```