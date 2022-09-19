> @SEMilfred: Note that this is very WIP.
> The intend is to outline patterns in our programming, to not having to run into the same issues again and again.


## Styling

By default we use TailwindCSS 2.X to manage our CSS. This can be configured in `~/tailwind.config.js`. By using tailwind a lot of the need for resetting / overwriting default styles is removed and the needed style is easily applied.

[Tailwind docs](https://tailwindcss.com/docs).

If some global styling for e.g. a button needs to be abstracted and made available as reusable css objects the following must be done (buttons example)

1. Create a file `~/assets/{{solution name}}/css/objects/button.css`.
2. Add import of file in `~/assets/{{solution name}}/css/index.css`

### Syntax in file

```css
.o-button {
	/* Baseline styling for all buttons */
}

.o-button--{variant-name} {
	/* Variant specific styling */
}

/**
 * Simplified example
 */
.o-button {
	padding: 5px 15px;
	border-radius: 9999px;
}

.o-button--dark {
	color: #fff;
	background-color: #333;
}

.o-button--dark:hover {
	color: #333;
	background-color: transparent;
	border: 2px solid #333;
}
```

### Class name conventions

We use BEM as our naming convention with a minor SMACSS influence as well when we are working with eg. buttons, links and other elements that benefits by being a CSS object.

### _Component classes_

```js
Components:		`.c-my-component`

BlockList components: 	`.c-block-list-my-component`

Doctype components: 	`.d-my-component`

Layout components: 	`.l-my-component`
```

### _Other classes_

```js
Utilities	`.u-name` - Custom single target rule like `.px-{n}` from tailwind.

Scopes		`.s-name` - For targeting nested html with no or little markup control.

Objects		`.o-name` - Custom css components for single targets or small compositions e.g. buttons.

Js handles: 	`.js-name` || `#js-name` - (Only used for JS interaction and not for styling)

Transitions	`.t-name` - Like objects, but only for transition use
```

---



## Label Classes

### Problem

> All those Tailwind utility classes makes it really hard to debug my code on inspection in the browser, as nothing tells me which component or context the issues are happening at! I want some way to see when a component starts.

### Solution / Pattern: Label Classes (and BEM!)

...

## Component Styles Carefree of Context

### Problem

> When inserting a component, I need to know that I can apply styling to the component (the outer-most shell), without worrying about it clashing with styles from the component itself. This is especially true when it comes to applying Tailwind utility classes, as adding a utility class doesn't necessarily overwrite a preset value/existing utility class from the component itself.

### Example

Note that this example is based around Tailwind classes. But the underlying issues can happen in ordinary CSS as well.
Let's say we use a component like this:

```vue
<MyComponent class="w-30" />
```

This could, for the sake of the example, compile to:
```vue
<div class="c-my-component w-40 mx-auto >=720:w-50 w-30">
    ...
</div>
```
...assuming the component itself already supplies a width and other utility classes internally.
Assuming our width has been defined in a logical order (30 before 40 before 50), the CSS cascade would make certain that our `w-30` value does absolutely nothing, as it is overwritten by `w-40` right away. Even if, for some reason, the values are defined in opposite order, the screen value `>=720:` will make sure that `w-50` overwrites `w-30` on screen widths larger than 720px.

### Solutions / Patterns

#### Pattern 1: No styling on the outer shell

The best solution if possible is to not have any styles/utilities on the outer shell at all and only have the `.c-my-component` label class. This way the context in which the component is used, is in full control. In many cases this can be done without issue. In some cases it can be done by adding an extra shell `div` or something similar around the component, and then set the original outer shell to use `w-full h-full`, like this:

```vue
<div class="c-my-component">
    <div class="w-full h-full text-red bg-blue p-20">
        ...
    </div>
</div>
```

However, always adding extra shells can lead to too many nesting levels, which can be a bother to look at, which leads us to another pattern...

#### Pattern 2: Use ordinary CSS on the outer shell through the label class

...