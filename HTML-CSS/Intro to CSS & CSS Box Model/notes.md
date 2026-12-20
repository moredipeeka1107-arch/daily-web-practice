# CSS – FONT & TEXT PROPERTIES

## 1. Font Family (`font-family`)

The `font-family` property specifies **which font style/typeface** is used for text.

**Syntax:**

```css
selector {
  font-family: "Roboto";
}
```

**Example:**

```css
.main-heading {
  font-family: "Roboto";
}

.paragraph {
  font-family: "Open Sans";
}
```

**Important Points:**
- Import Google Fonts before using fonts that are not available by default.
- Font names must be spelled correctly.
- Use quotation marks around font names containing spaces or when following the lesson's quoted format.

**Google Fonts Import Example:**

```css
@import url("https://fonts.googleapis.com/css2?family=Roboto&display=swap");
```

**Valid value:** `"Roboto"`

## 2. Font Size (`font-size`)

The `font-size` property specifies **the size of the text**.

**Syntax:**

```css
selector {
  font-size: 20px;
}
```

**Example:**

```css
.main-heading {
  font-size: 36px;
}

.paragraph {
  font-size: 28px;
}
```

**Important Points:**
- Add `px` after the number.
- No space between the number and `px`.
- Don't put quotation marks around the value.

**Valid value:** `20px`

## 3. Font Style (`font-style`)

The `font-style` property specifies whether text appears normal, italic or oblique.

**Common Values:**

| Value | Description |
|---|---|
| `normal` | Normal text |
| `italic` | Italic/slanted text |
| `oblique` | Slanted text |

**Example:**

```css
.main-heading {
  font-style: italic;
}

.paragraph {
  font-style: normal;
}
```

**Remember:** `italic` makes the text appear slanted.

## 4. Font Weight (`font-weight`)

The `font-weight` property specifies **how thick or thin the text appears**.

**Common Values:**

| Value | Description |
|---|---|
| `normal` | Normal thickness (400) |
| `bold` | Bold thickness (700) |
| `bolder` | Bolder than the inherited weight |
| `lighter` | Lighter than the inherited weight |
| `100–900` | Numeric font weights |

**Numeric Font Weights:**

- `100` – Thin
- `200` – Extra Light
- `300` – Light
- `400` – Normal
- `500` – Medium
- `600` – Semi Bold
- `700` – Bold
- `800` – Extra Bold
- `900` – Black

**Example:**

```css
.main-heading {
  font-weight: bold;
}

.paragraph {
  font-weight: 200;
}
```

**Important:** Numeric values range from 100 to 900, generally in multiples of 100.

## 5. Text Decoration (`text-decoration`)

The `text-decoration` property adds decorative lines to text.

**Common Values:**

| Value | Description |
|---|---|
| `underline` | Adds a line below text |
| `line-through` | Adds a line through text |
| `overline` | Adds a line above text |
| `none` | Removes text decoration |

**Example:**

```css
.main-heading {
  text-decoration: underline;
}

.paragraph {
  text-decoration: line-through;
}
```

**Remember:** `line-through` must contain a hyphen.

## 6. Combined Example

```css
.main-heading {
  font-family: "Roboto";
  font-size: 36px;
  font-style: italic;
  font-weight: bold;
  text-decoration: underline;
}

.paragraph {
  font-family: "Open Sans";
  font-size: 20px;
  font-style: normal;
  font-weight: 400;
  text-decoration: none;
}
```

## QUICK REVISION

| Property | Purpose | Example |
|---|---|---|
| `font-family` | Changes font typeface | `"Roboto"` |
| `font-size` | Changes text size | `20px` |
| `font-style` | Changes text style | `italic` |
| `font-weight` | Changes text thickness | `bold` |
| `text-decoration` | Adds decorative lines | `underline` |

**INTERVIEW TIP:** Don't confuse these properties:
- `font-size` → How big is the text?
- `font-family` → Which typeface is used?
- `font-style` → Is the text italic or normal?
- `font-weight` → How thick is the text?
- `text-decoration` → Does the text have an underline, overline or line-through?
