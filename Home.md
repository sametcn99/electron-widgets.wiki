# How to create your own widget
## index.html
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

### Title Tag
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
[Scroll to Top](#how-to-create-your-own-widget)
## Writing JavaScript
When you're writing JavaScript in your widget, there are some limitations and some useful features. The limitations stem from Electron's context isolation, which is implemented for security reasons.
Context Isolation is a feature that ensures both your `preload` scripts and Electron's internal logic run in a separate context from the website you load in a [`webContents`](https://www.electronjs.org/docs/latest/api/web-contents). This is crucial for security as it prevents the website from accessing Electron internals or the powerful APIs your preload script has access to.

However, there are some features available in the built-in preload script. You can utilize functions such as:
- Parsing RSS feed URLs
- Parsing OPML files to JSON
- Getting location
- Getting system information
- Getting disk usage
- Opening external apps
- Opening external URLs
- Opening external directories

Exploring the source code is indeed a great way to understand how things work. It allows you to dive deep into the implementation details, see how different components interact with each other, and gain insights into best practices and patterns used in the codebase.
[Scroll to Top](#how-to-create-your-own-widget)

## Frameless Window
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
[Scroll to Top](#how-to-create-your-own-widget)

## Transparent Window
If you don't add `background-color` property to the `body` or `root` in your styles, the window will be transparent.
[Scroll to Top](#how-to-create-your-own-widget)

## Best practice to render an array data
```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Array Render Example</title>
<style>
  ul {
    list-style-type: none;
    padding: 0;
  }
</style>
</head>
<body>
  <h1>Array Render Example</h1>
  <ul id="list-container">
    <!-- List will be created here -->
  </ul>

  <script>
    // Sample array
    var items = ['Apple', 'Pear', 'Banana', 'Strawberry'];

    // Container where the list will be created
    var listContainer = document.getElementById('list-container');

    // Function to render items onto the screen
    function renderItems() {
      // First, clear the existing list
      listContainer.innerHTML = '';

      // Create a node for each item in the array
      items.forEach(function(item) {
        var listItem = document.createElement('li');
        listItem.textContent = item;

        // Clone the node and append it to the list
        var clonedNode = listItem.cloneNode(true);
        listContainer.appendChild(clonedNode);
      });
    }

    // Render items when the page loads
    renderItems();
  </script>
</body>
</html>
```

The code snippet allows dynamic display of an array's content as a list on a webpage via the cloneNode method. Here's the process simplified:

A function called renderItems takes an array (items) and a container (listContainer) as parameters. It iterates over the array with forEach, creating a new list item for each element, assigning it the array element's value. This item is then cloned using cloneNode and appended to the list container. The use of cloneNode ensures each list item is independent, facilitating dynamic updates to the content when the page loads or the array changes.

Additionally, the use of querySelector suggests that elements within the cloned nodes can be selected and altered, offering more customization and control over the content displayed.
[Scroll to Top](#how-to-create-your-own-widget)

## Developer Console
To open the developer console in browser windows, you can usually focus the window and press the `F12` key or `CTRL + Shift + I`. This will open the developer tools panel where you can navigate to the "Console" tab to access the JavaScript console. From there, you can interact with the webpage, execute JavaScript code, and view console logs and errors.

Using the developer console can significantly streamline the development process and help you build and debug web applications more effectively.
[Scroll to Top](#how-to-create-your-own-widget)

## Responsive Design
Designing responsive widgets is crucial to ensure a seamless user experience across various screen sizes and resolutions. Here are some best practices to follow when designing responsive widgets for the Widget Windows Utility:

1.  **Flexible Layouts:**  Use relative units like percentages instead of fixed units like pixels. This allows the widget to resize according to the window size.
    
2.  **Media Queries:**  Use media queries to apply different styles for different screen sizes. This can help you adjust the layout, font size, and other design elements based on the screen size.
    
3.  **Scalable Images:**  Ensure that your images can scale without distortion. You can use CSS properties like  `max-width`,  `height: auto;`  to make images responsive.
    
4.  **Testing:**  Test your widget on various screen sizes to ensure it looks and functions as expected. You can use the browser's developer tools to simulate different screen sizes.
    
5.  **Mobile First:**  Design for smaller screens first and then scale up for larger screens. This approach ensures that your design will look good on mobile devices, which is important as more users are accessing content on their phones.
    

Remember, the goal of responsive design is to make your widget look and function well on any screen size. By following these best practices, you can create a widget that provides a great user experience regardless of the device or screen size.
Opening the developer console can indeed enhance the development experience. It allows you to inspect elements.
[Scroll to Top](#how-to-create-your-own-widget)

## Installation of a widget
You can install your widget using the app's main window by clicking the `add widget` button. This action will automatically install your widget with a preset configuration. After installation, you can modify the configuration as needed.

Alternatively, you can manually move your created widget folder to the `electron-widgets` folder located in your Documents directory. Once the widget folder is placed there, you'll need to add your own configuration to the "widgets.json" file.

Both methods offer flexibility in installing and configuring widgets, allowing you to customize their behavior according to your preferences.
[Scroll to Top](#how-to-create-your-own-widget)

## Hot Reload
The "Hot Reload" feature enables automatic reloading of all widgets within the application as you make changes to their code, ensuring that you can instantly view and assess the effects of your modifications.
[Scroll to Top](#how-to-create-your-own-widget)

## Widgets.json
`widgets.json` is handling your widgets config. When widget is set visible, the application is reading config from widget.json and creating with it.
### WidgetConfig types
Avaible config types:
```typescript
interface WidgetConfig {
  title: string;
  visible: boolean;
  created_at: string;
  creator: string;
  width: number;
  height: number;
  x: number;
  y: number;
  locked: boolean;
  resizable: boolean;
  alwaysOnTop: boolean;
}
```
[Scroll to Top](#how-to-create-your-own-widget)