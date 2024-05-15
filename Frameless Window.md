# Frameless Window

To create a frameless window, you need to change these keys in your `widgets.json` file like this:

```json
"your-widget-name":  {
	"title":  "your-widget-name",
	"transparent":  true,
	"autoHideMenuBar":  true,
	"titleBarStyle":  "hidden",
	"thickFrame":  false,
	"frame":  false,
	"hasShadow":  false
}
```

If you require a frameless window, window drag functionality will not work without some modification in your styles.css. You need to add `-webkit-app-region: drag;` to an element. However, when you add this to elements requiring user interaction, users will not be able to interact with those elements. To resolve this problem, you can add the `-webkit-app-region: drag;` property to text tags like `<h1>`, `<p>`, `<span>`, or similar elements.

Or you can paste this to your style:

```css
input,
button,
select,
textarea,
a,
form,
label,
iframe,
details,
audio,
video,
area,
details,
embed,
menu,
object,
svg,
canvas,
meter,
progress {
  -webkit-app-region: no-drag;
}
```

## Transparent Window

If you don't add `background-color` property to the `body` or `root` in your styles, the window will be transparent.
