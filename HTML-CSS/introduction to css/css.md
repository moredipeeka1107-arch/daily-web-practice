# HTML & CSS – CONTAINER ELEMENT AND TEXT ALIGNMENT

## 1. HTML Container Element (`<div>`)

- The `<div>` element defines a **container** used to group multiple HTML elements.
- It helps organize webpage content.
- It is a block-level element.

**Example:**

```html
<div>
  <h1>Tourism</h1>
  <p>Plan your trip wherever you want to go.</p>
  <button>Get Started</button>
</div>
```

**Important:** `<div>` groups elements together so CSS can be applied to the entire group.

## 2. CSS Syntax

CSS is used to style HTML elements.

**Basic Syntax:**

```css
selector {
  property: value;
}
```

**Example:**

```css
.h-center {
  text-align: center;
}
```

**Understanding the Syntax:**

| Part | Meaning |
|---|---|
| `.h-center` | Selector (class selector) |
| `text-align` | CSS Property |
| `center` | Property Value |

**Remember:**
- Selector → Selects the HTML element to style.
- Property → Specifies what to change.
- Value → Specifies how to change it.

## 3. CSS `text-align` Property

The `text-align` property specifies the **horizontal alignment of text** inside an HTML element.

**Syntax:**

```css
.h-center {
  text-align: center;
}
```

**Common Values:**

| Value | Description |
|---|---|
| `left` | Aligns text to the left |
| `center` | Aligns text to the center |
| `right` | Aligns text to the right |

**Examples:**

```css
.h-left {
  text-align: left;
}

.h-center {
  text-align: center;
}

.h-right {
  text-align: right;
}
```

## 4. Combined HTML & CSS Example

**HTML:**

```html
<!DOCTYPE html>
<html>
  <head>
  </head>
  <body>
    <div class="h-center">
      <h1>Tourism</h1>
      <p>Plan your trip wherever you want to go.</p>
      <button>Get Started</button>
    </div>
  </body>
</html>
```

**CSS:**

```css
.h-center {
  text-align: center;
}
```

**Output:** The heading, paragraph and button text/content are horizontally centered within the container.

## QUICK REVISION

- `<div>` → Groups HTML elements inside a container.
- CSS → Styles HTML elements.
- Selector → Selects elements.
- Property → What you want to style.
- Value → How you want to style it.
- `text-align` → Controls horizontal text alignment.
- `center`, `left`, `right` → Common `text-align` values.

**INTERVIEW TIP:** The `text-align` property aligns inline content, such as text, horizontally within its containing block. It does not directly center a block element itself.


# CSS – TEXT COLOR & BACKGROUND COLOR

## 1. CSS `color` Property

The `color` property specifies the **text color** of an HTML element.

**Syntax:**

```css
selector {
  color: value;
}
```

**Example:**

```css
.main-heading {
  color: blue;
}

.paragraph {
  color: grey;
}
```

**Common Color Values:**

- `blue`
- `grey`
- `lightblue`
- `orange`
- `red`
- `green`

**Remember:** `color` changes the text color, not the background color.

## 2. CSS `background-color` Property

The `background-color` property specifies the **background color** of an HTML element.

**Syntax:**

```css
selector {
  background-color: value;
}
```

**Example:**

```css
.card {
  background-color: lightblue;
}
```

This applies a light blue background to the entire element.

## 3. Combined HTML & CSS Example

**HTML:**

```html
<!DOCTYPE html>
<html>
  <head>
  </head>
  <body>
    <div class="card">
      <h1 class="main-heading">Tourism</h1>
      <p class="paragraph">
        Plan your trip wherever you want to go.
      </p>
    </div>
  </body>
</html>
```

**CSS:**

```css
.card {
  background-color: lightblue;
}

.main-heading {
  color: blue;
}

.paragraph {
  color: grey;
}
```

**Output:**
- The card gets a light blue background.
- The heading text becomes blue.
- The paragraph text becomes grey.

## QUICK REVISION

| CSS Property | Purpose |
|---|---|
| `color` | Changes text color |
| `background-color` | Changes background color |

**INTERVIEW TIP:** Don't confuse `color` with `background-color`. The first styles the text; the second styles the element's background.
