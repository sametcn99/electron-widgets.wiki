# index.html

Create an index.html in your `your-widget-name` folder

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <link rel="stylesheet" href="./style.css">
    <!-- Don't add title tag here /> -->
  </head>
  <body>
	<script src="./index.js"></script>
  </body>
</html>
```

You can separate the styles and the script codes to another file and import to html file. (recommended)

## Title Tag

If you need a title tag in html file you need to add the same title in your config. For example:

```json
{
"clock":  {
	"title":  "clock",
	"visible":  false,
	"created_at":  "24.03.2024",
	"updated_at":  "24.03.2024",
	"creator":  "sametcn99",
	"width":  350,
	"height":  200,
	"transparent":  true,
	"autoHideMenuBar":  true,
	"titleBarStyle":  "hidden",
	"resizable":  true,
	"maximizable":  false,
	"minimizable":  false,
	"skipTaskbar":  true,
	"thickFrame":  false,
	"frame":  false,
	"hasShadow":  false
}
```

```html
<title>clock</title>
```
