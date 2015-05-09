### **`important`**

Apply **`!important`** to all properties under the block.

```scss
@include important {
    // Include important mixin here.
}
```

**Example**

```scss
.input-text {
  @include important {
    @include appearance(initial);
  }

  @include block(100% none);

  margin: 0;
}
```

**Result**

```css
.input-text {
  -webkit-appearance: initial !important;
  -moz-appearance: initial !important;
  -ms-appearance: initial !important;
  -o-appearance: initial !important;
  appearance: initial !important;
  display: block;
  width: 100%;
  margin: 0;
}
```
***

### **`prefixer`**

Add vendor prefix to css properties.

```scss
@include prefixer($prop, $value);
```

**Params**

- **`$prop`** - CSS property name. E.g: **`appearance`**
- **`$value`** - CSS property value. E.g: **`inherit`**

**Example**

```scss
// Using prefixer directly to classes.
.input-text {
  @include prefixer(appearance, inherit);
}

// Using prefixer to compose mixin.
@mixin appearance($value: none) {
  @include prefixer(appearance, $value);
}
.input-text {
  @include appearance(inherit);
}
```
***


