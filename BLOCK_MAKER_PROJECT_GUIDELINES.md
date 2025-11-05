# Block Maker Project Guidelines

The purpose of this document is to provide comprehensive guidelines for creating blocks using the Block Maker tool. These guidelines are designed to help partners build customizable blocks that can be used in the editor to construct websites, including homepages and shopping malls. All content must be incorporated without omission, and blocks should be structured with separated `<style>`, `<template>`, `<script>`, and setting + property configurations where applicable.

Partners can receive assistance with block creation and syntax-related queries through the Block Maker GPT.

## Basic Concepts

**User**
The person who uses the editor to create and operate a website.

**Website**
A site created through the editor, where visitors (and buyers) can view content or purchase products.
The website includes both 'homepages' without shopping features and 'shopping malls' with shopping features.

**Editor**
A tool for creating websites.
Users use the editor to configure and design sites and pages, and publish (make public) them.
Users can insert blocks into the website via the editor and configure them.
During website creation, users can check the configuration and design in advance via preview before publishing.

**Block**
A design unit that can be inserted into website pages via the editor to compose pages.
A block can be inserted to occupy an entire row or within a column in a row.
One block can be inserted into multiple positions across multiple pages via the editor, and designed separately at each insertion position.

**Block Maker**
A tool for creating blocks.
Blocks created through the Block Maker can be used in the editor to compose websites.

**Setting Builder**
A tool for creating a setting panel where users can directly configure the block's content, behavior, or design via the editor.
It can be accessed by selecting a specific block and clicking the [Setting Builder] tab in the code editing window that appears.

## "Hello Block Maker!" — Basic Syntax Introduction

Blocks are created using basic knowledge of HTML/CSS/JavaScript!
Simple blocks can be implemented with just HTML/CSS, but for blocks with complex behaviors, basic HTML/CSS/JavaScript knowledge is required.

Example code for a block that includes a red "Hello Block Maker" text in an <h1> tag and outputs a description when a <button> is clicked:

**Style:**
```html
<style>
h1 { color: red; font-size: 24px; }
</style>
```

**Template:**
```html
<template>
<h1>Hello Block Maker!</h1>
<ul>
<li>Title color: red</li>
<li>Title size: 24px</li>
</ul>
<button>View Description</button>
</template>
```

**JS (Script):**
```html
<script>
const container = bm.container;
const context = bm.context;
function clicked(e) {
  e.preventDefault();
  if (e.target.matches('button')) {
    alert(`The title color is red and the size is 24px!`);
  }
}
container.addEventListener('click', clicked, true);
</script>
```

### Basic Block Syntax Explanation

One block consists of one code file.
One block can be largely composed of three top-level HTML tags: <style>, <template>, <script>, and only one per tag at the top level.

- **<style>**: Input the style (CSS) for the block to be implemented.
- **<template>**: Input the basic template (HTML) for the block to be implemented.
- **<script>**: Input the JavaScript code for the block.

## "{{property.myHelloPhrase}} Block Maker!" — Creating Blocks Users Can Configure

Context object example containing settings (property) defined through the Setting Builder and their values:

```json
{
  // Unique ID for each block inserted into the website.
  "id": "...",
  // Block settings defined through the Setting Builder are included in property.
  "property": {
    "myHelloPhrase": "🖐🏻",
    "myColor": "blue",
    "myFontSize": 36
  },
  ...
}
```

Now users can set the color and font size of <h1>, and modify the "Hello" phrase.

Example code:

**Style:**
```html
<style>
h1 { color: {{property.myColor}}; font-size: {{property.myFontSize}}px; }
</style>
```

**Template:**
```html
<template>
<h1>{{property.myHelloPhrase}} Block Maker!</h1>
<ul>
<li>Title color: {{property.myColor}}</li>
<li>Title size: {{property.myFontSize}}px</li>
</ul>
<button>View Description</button>
</template>
```

**JS (Script):**
```html
<script>
const container = bm.container;
const context = bm.context;
function clicked(e) {
  e.preventDefault();
  if (e.target.matches('button')) {
    const myColor = context.property.myColor;
    const myFontSize = context.property.myFontSize;
    alert(`The title color is ${myColor} and the size is ${myFontSize}px!`);
  }
}
container.addEventListener('click', clicked, true);
</script>
```

### Sudden Scenario!

During block creation, there's a request for the user of the block to support direct modification of color, font size, or part of the content within the <h1> tag.
Unfortunately, the user can't modify code directly, so they always contact for code changes when wanting to alter content or design.

### Configurable Blocks for Users

Block Maker functionally supports users customizing blocks without code changes, allowing direct setting of content, design, and behavior.

1. Define customizable settings (Setting) for the block via the Setting Builder.
2. Support accessing and using setting values in the block code via context.
3. Users insert the block into pages in the editor and customize to their taste!

### Context

Context is a kind of JSON object containing data that can be referenced and used for drawing the block's UI or block behavior.
The context object has an id field, and even the same block inserted in multiple positions has a unique ID each.
During block creation, settings and values (default or user-set) defined through the Setting Builder are passed as key-value pairs in the property object within the context object.
By using the Setting Builder and property in the context object, you can create blocks where users can set UI or behavior in the editor without code modification.
The context object can be accessed and used in all tags: <style>, <template>, <script>.

- **<style>**: Access context object via Handlebars.js syntax.
- **<template>**: Access context object via Handlebars.js syntax.
- **<script>**: Access context object via bm.context.

The context object is also used in other situations besides id and property.
For details, refer to the <data> tag content as well.

### Does Handlebars.js Syntax Seem Difficult? Do I Need to Know It All?

If you're simply reading and using user-set values in HTML/CSS, you don't need to know all the syntax in detail—just remember the {{property.*}} syntax for accessing property values!

### <style> Tag

Example of style written in CSS & Handlebars.js:

**Style:**
```html
<style>
h1 { color: red; /* Access property value in context object via Handlebars.js syntax */
font-size: {{property.myFontSize}}px; }
</style>
```

You can input CSS code to be applied to the block.
The input CSS is isolated and applied per block inserted into the website.
Unlike general CSS syntax, it additionally supports Handlebars.js syntax.
You can use Handlebars.js syntax to access context values and utilize them for dynamic design composition.
If not composing dynamic designs with context values, it's fine to input only basic CSS code without Handlebars.js syntax.

### The Basic HTML Design Looks Weird!

Blocks created through Block Maker have most default CSS styles reset in the browser to provide the most consistent block UI possible across various devices and themes.

### <template> Tag

Example of template written in HTML & Handlebars.js:

**Template:**
```html
<template>
<h1>Hello Block Maker!</h1>
<!-- Access property value in context object via Handlebars.js syntax -->
<p>{{property.myDescription}}</p>
</template>
```

Example of how the written template is rendered on the website:

```html
<!-- Block Container area -->
<div>
<!-- The template's HTML is drawn inside the block container. -->
<h1>Hello Block Maker!</h1>
<p>Description about Block Maker.</p>
</div>
```

You can input the basic HTML template for the block.
The written HTML template is automatically rendered inside the block container.
Unlike general HTML syntax, it additionally supports Handlebars.js syntax.
You can use Handlebars.js syntax to access context values and utilize them for dynamic HTML composition.
If not composing dynamic HTML with context values, it's fine to input only basic HTML code without Handlebars.js syntax.

### Block Container

The HTML DOM container that wraps the input block template and actually draws it inside.
There is only one block container per block, and it can be seen as the parent container of the written HTML template.
In the <script> tag, you can access and use the DOM object of the block container via bm.container syntax.

### <script> Tag

Notes when using <script> tag:
When using external libraries (jQuery, etc.), you can set common code and use it in the <script> tag, but unless absolutely necessary, aim for pure JavaScript (Vanilla JavaScript) as it can cause site speed degradation.

Example script and accessible bm variable in the block:

**JS (Script):**
```html
<script>
const container = bm.container;
const context = bm.context;
container.addEventListener('click', e => {
  e.preventDefault();
  if (e.target.matches('h1')) {
    // When <h1> tag is clicked, output the message set by the user in the editor
    alert(context.property.myAlertMessage);
    // Process customer logout
    bm.do('logout');
  }
}, true);
</script>
```

You can write JavaScript code in the <script> tag to control the block's behavior.
The written <script> code is executed after <template> and <style> are drawn.
For other syntax patterns in the <script> tag, also refer to <script> Tag Usage — Good vs. Bad.

### bm

In the <script> tag, you can access a variable called bm, and through bm, access information related to the block.
The bm variable is isolated per block inserted into the website.

**bm.context**
Access the context object to utilize it in block functionality or UI composition.
When creating blocks using the context object in the <script> tag, refer to bm.onContextChange and editor preview support together.

**bm.container**
The DOM object of the block container.
Generally used for binding DOM events (mouse clicks, etc.) or querying HTML inside the block container.

**bm.onContextChange**
A space to define a callback function that executes when there is a change in the context object.

**bm.onDestroy**
A space to define a callback function that executes when the block is removed (due to page navigation or DOM removal, etc.).
Useful when cleanup work is needed when the block is removed from the page.
- Release timers set with setInterval(...), setTimeout(...), etc.
- Clean up DOM event listeners registered with addEventListener(...), removeEventListener(...), etc.
- Release observers like MutationObserver, IntersectionObserver, etc.
- Initialize global variables or cache objects referencing external states or resources

For more details, also refer to 🗨️ When setting timers, events, observers, etc. in blocks, please use bm.onDestroy to write cleanup code.

**bm.do(action)**
Call action functions provided by Block Maker.
Currently available actions with bm.do():
bm.do('logout'): Logs out the logged-in customer.

### <script> Tag Usage — Good vs. Bad

Good:
```html
<script>
// Manage and use necessary variables separately from bm, bm.context
let myCounter = 0;
bm.container.addEventListener('click', e => {
  e.preventDefault();
  myCounter = myCounter + 1;
});
</script>
```

Bad:
```html
<script>
// Assign and use variables to bm.context
bm.context.myCounter = 0;
bm.container.addEventListener('click', e => {
  e.preventDefault();
  bm.context.myCounter = bm.context.myCounter + 1;
});
</script>
```

Do not directly modify values inside bm or bm.context objects via JavaScript code.
In the future, we plan to add more syntax to utilize bm or bm.context in code, so directly modifying them may cause unexpected side effects later.

Good:
```html
<script>
bm.container.innerHTML = '<h1>Hello!</h1>';
// Delegate DOM events to the block container and branch in the callback
bm.container.addEventListener('click', e => {
  e.preventDefault();
  if (e.target.matches('h1')) {
    alert('<h1> tag was clicked.');
  }
}, true);
// Create a new <h1> tag after 1 second
setTimeout(() => {
  bm.container.innerHTML = '<h1>☺️Click to open a window!</h1>';
}, 1000);
</script>
```

Bad:
```html
<script>
bm.container.innerHTML = '<h1>Hello!</h1>';
// Directly bind DOM events to HTML elements drawn in the block container
const h1 = bm.container.querySelector('h1');
h1.addEventListener('click', e => {
  e.preventDefault();
  alert('<h1> tag was clicked.');
});
// Create a new <h1> tag after 1 second
setTimeout(() => {
  bm.container.innerHTML = '<h1>😢No window opens on click...</h1>';
}, 1000);
</script>
```

When binding events to DOM like UI clicks, it's good to bind to the upper container, the block container (bm.container), and handle branching in the callback function.
No need to re-bind DOM events even if the HTML structure or content inside the block container changes.
Even when dynamically modifying UI using <script> tag in the created block, using the upper block container method causes fewer side effects.
It helps with natural operation in editor preview support.

Good:
```html
<script>
// Set a timer to output a message every 1 second
const interval = setInterval(() => {
  console.log('⏱️ The block is still on the page! (Operating every 1 second)');
}, 1000);
// Clean up the timer when the block is removed
bm.onDestroy = () => {
  console.log('🧹 The block disappeared, so stopped the timer!');
  clearInterval(interval);
};
</script>
```

Bad:
```html
<script>
// Set a timer to output a message every 1 second
const interval = setInterval(() => {
  console.log('⏱️ The block is still on the page! (Operating every 1 second)');
}, 1000);
// Doesn't clean up the timer, so it continues running even after the block disappears...
</script>
```

When setting timers, events, observers, etc. in blocks, please use bm.onDestroy to write cleanup code.
If code continues to run after the block is removed, it may cause performance degradation or unexpected behavior.
Please utilize it for memory leak prevention and clean state management!

## <data> Tag

Example using <data> tag to utilize customer and cart information:

**Data Request:**
```html
<!-- Request data outside the block using <data> tag -->
<data value="$page" />
<data value="$cart" />
<data value="$customer"/>
```

**Style:**
```html
<style>
...
</style>
```

**Template:**
```html
<template>
{{#if (eq page.name "HOME")}}
<h1>Welcome!</h1>
{{/if}}
{{#if customer}}
<h2>Hello {{customer.name.full}}!</h2>
{{else}}
<h2>Hello Visitor!</h2>
{{/if}}
<p>You have {{cart.count}} items in your cart.</p>
{{#if customer}}
<button>Logout</button>
{{/if}}
</template>
```

**JS (Script):**
```html
<script>
const container = bm.container;
const context = bm.context;
bm.onContextChange = () => {
  // Executed when data or state fetched via <data> tag changes.
  console.log(context.page);
  console.log(context.customer);
  console.log(context.cart);
};
function clicked(e) {
  e.preventDefault();
  if (e.target.matches('button')) {
    // Tip: Logout processing when logout button is pressed!
    bm.do('logout');
  }
}
container.addEventListener('click', clicked, true);
</script>
```

The <data> tag allows using values automatically provided by the site in the block.
Unlike <style>, <template>, and <script> tags, the <data> tag doesn't necessarily need to be declared in the block.
Declare and use the <data> tag when fetching necessary data in the block.
Currently available values for <data> tag's value:
- $page: Current page information
- $customer: Logged-in customer information
- $cart: Cart information

In <style>, <template> tags, use like {{page.name}}, {{customer.name.full}}, {{cart.count}}.
In <script> tag, access via bm.context.page, bm.context.customer, bm.context.cart.

States are automatically reflected when changed!
- Page value changes when page moves.
- Customer value changes when customer logs in or out.
- Cart value changes when items are added or removed from cart.
When such changes occur, context value automatically changes, and bm.onContextChange function executes.

**$page: Current Page Information**
```json
{
  "name": "HOME", // Page identifier
  "path": "/" // Page path
}
```
Refer to website major pages information together.

**$customer: Logged-in Customer Information**
```json
{
  // Logged-in customer info (null if not logged in)
  "id": "...", // Unique ID of logged-in customer
  "name": {
    "full": "Kim Block" // Full name of logged-in customer
  }
}
```

**$cart: Cart Information**
```json
{
  "count": 1, // Number of items added
  "total": {
    "items": {
      "price": {
        "original": 40000, // Total before discount for added items
        "sale": 32000 // Total after discount for added items
      },
      "discounted": 8000 // Total discount for added items
    }
  }
}
```

## Editor Preview Support

**Style:**
```html
<style>
h1 { /* Automatically reflected in preview when user changes block setting value (property.myColor) in editor. */
color: {{property.myColor}}; }
</style>
```

**Template:**
```html
<template>
<!-- Automatically reflected in preview when user changes block setting value (property.myHelloPhrase) in editor. -->
<h1>{{property.myHelloPhrase}} Block Maker!</h1>
<p></p>
</template>
```

**JS (Script):**
```html
<script>
const container = bm.container;
const context = bm.context;
const p = container.querySelector('p');
// Reflected once initially, but not automatically reflected when user changes block setting value (property.myContents) in editor.
p.innerHTML = context.property.myContents;
</script>
```

Configurable blocks allow users to insert the block in the editor and then set the defined setting values (property in context object) via the panel.
When users set the block in the editor, they expect the set values to be immediately reflected in the preview.

### Editor Preview Features by Tag

Property values in use in <template> and <style> tags are automatically detected and reflected in the editor preview for immediate confirmation.
<script> tag is also initially reflected when <script> tag operates, same as <template> and <style>.
However, unlike <template> and <style> tags, <script> tag does not automatically reflect in the preview when users change block setting values unless separate syntax is handled.
For details, refer to Supporting Preview in <script> Tag.

Supporting Preview in <script> Tag:
```html
<script>
const container = bm.container;
const context = bm.context;
const p = container.querySelector('p');
// Reflect setting value (property.myContents) on initial execution
p.innerHTML = context.property.myContents;
// Handle reflection when user changes block setting value (property.myContents) afterward
bm.onContextChange = () => {
  const p = container.querySelector('p');
  p.innerHTML = context.property.myContents;
};
</script>
```

When users set the defined setting values (property in context object), causing changes in property values, Block Maker judges a change in context object and executes the function defined in bm.onContextChange.
By defining a callback function in bm.onContextChange and writing code to reflect changes in property values to the block's UI and behavior, you can create blocks that reflect well in previews.

## Settings

Settings are configuration items for the block defined by the block creator.
Users using the block can directly set each setting's value in the editor.
Even for the same block, various contents, styles, and settings can be supported depending on setting values.

### Supported Setting Types

| Type        | Description                                                                 | Value Example                                                                 |
|-------------|-----------------------------------------------------------------------------|-------------------------------------------------------------------------------|
| TEXT        | Input a single line of text. E.g., used for titles or button text.          | "myText": "Summer Sale Event"                                                 |
| CHECKBOX    | Select whether to set or use. E.g., used for display or emphasis settings.  | "myCheckbox": true                                                            |
| RADIO       | Select one from multiple options. E.g., used for alignment, placement.      | "myRadio": "center"                                                           |
| SELECT      | Select one from dropdown. E.g., used for design theme or language selection.| "mySelect": "Korean"                                                          |
| RANGE       | Set number with slider. E.g., useful for spacing, opacity, column count.    | "myRange": 6                                                                  |
| TEXTAREA    | Input multiple lines of text. E.g., suitable for descriptions or notices.   | "myTextarea": "30% off until year-end"                                        |
| RICH_TEXT   | Input text with HTML applied. E.g., used for formatted descriptions.        | "myRichText": "<p>HTML text</p>"                                              |
| COLOR_PICKER| Select color. E.g., used for background or accent colors.                   | "myColor": "#FF6600"                                                          |
| LIST        | Set list-type items. E.g., useful for FAQ lists, card contents.             | "myList": [ { "myTitle": "First item", ... }, { "myTitle": "Second item", ... } ] |
| IMAGE_PICKER| Upload image. E.g., used for banner images, icons.                          | "myImage": "https://example.org/image.png"                                    |
| VIDEO_PICKER| Upload video. E.g., used for short intro videos or demos.                   | "myVideo": "https://example.org/video.mp4"                                    |
| LINK        | Connect link (URL). E.g., used for buttons, banners, menus.                 | "myLink": { "id": null, "type": "url", "label": "https://example.org", "value": "https://example.org" } |
| MENU | Set link menu. ⚠️ Do NOT set id in settings - automatically assigned as "menus". E.g., used for navigation or footer menus. | "menus": [{ "id": "1", "name": "Link", "link": { "type": "url", "label": "https://example.org", "value": "https://example.org" }, "childMenus": [] }] |
| PRODUCT     | Select product. E.g., used for featured or recommended products.            | "products": { "data": [ { "id": "...", "product": { "id": "..." }, "option": { "id": "..." }, "variation": { "id": "..." }, "variant": { "id": "..." }, "slug": "...", "name": "Product Name", "summary": "Summary Description", "images": [ { "url": "https://example.com/image.png" } ], "price": { "original": 50000, "sale": 42500 }, "discounts": [ { "name": null, "type": "percentage", "discounted": 7500, "value": 15, "discountType": "default" } ] } ]} |

## Handlebars.js Syntax

In <style> and <template> tags, some Handlebars.js syntax is supported unlike general HTML/CSS.
Using Handlebars.js syntax, you can access and utilize context object values with {{…}} syntax in <style> and <template> tags to create configurable blocks.
Not only simply accessing the context object but also composing simple logic in <style> and <template> tags.

{{property.mySetting}} {{property.myNested.mySetting}}

{{…}} Syntax
Access context object values via {{…}} syntax.
Access nested values separated by ..

{{property.myHTMLContents}} -> &lt;h1&gt;Hello Block Maker!&lt;/h1&gt; {{{property.myHTMLContents}}} -> <h1>Hello Block Maker!</h1>

{{{…}}} Syntax
Almost the same as double braces ({{…}} syntax), but with triple braces, HTML content is expressed as is without escaping.

Example using basic {{#if}} statement:
```html
<style>
{{#if property.showWelcome}}
p { color: green; }
{{/if}}
</style>
<template>
{{#if property.showWelcome}}
<p>Nice to meet you!</p>
{{else}}
<p>Skipping the greeting...</p>
{{/if}}
</template>
```

Example using {{#if}} statement with helpers:
```html
<template>
{{#if (eq property.light 'green')}}
<p>Green light, you can cross.</p>
{{/if}}
{{#if (and (eq property.light 'green') (gte property.cars 1))}}
<p>Green light but there are 1 or more cars. Cross carefully.</p>
{{/if}}
</template>
```

{{#if}} {{else}} Syntax (+{{#unless}})
Branch processing with {{#if}} {{else}} statement.
If there's {{#if}}, it must always close with {{/if}}.
{{else}} can be inserted in the middle only if needed.
There's also {{#unless}} with opposite logic to {{#if}}.
In basic {{#if}} statement, false, undefined, null, "", 0, [] are all treated as falsy.
{{#if (helper ...)}}
You can extend {{#if}} usage by utilizing various convenience helpers.
Helpers allow using equality comparison (eq), inequality comparisons (gt, gte, lt, lte), logical operators (and, or), etc.

Context example for {{#each}}:
```json
{
  "property": {
    "items": [
      { "name": "Apple" },
      { "name": "Banana" },
      { "name": "Pineapple" }
    ]
  }
}
```

{{#each}} Syntax (+{{else}}):
```html
<template>
<ul>
{{#each property.items}}
<li>
{{#if @first}} <strong>[First item]</strong> {{/if}}
{{#if @last}} <strong>[Last item]</strong> {{/if}}
{{@index}}: {{name}}
</li>
{{else}}
<li>No items to display.</li>
{{/each}}
</ul>
</template>
```

{{#each}} statement is used to sequentially output array or object items.
If there's {{#each}}, must close with {{/each}}.
Adding {{else}} in the middle can be used for alternative content when array is empty.
Special keywords like @index, @first, @last can be used inside {{#each}}.
- @index: Current item's index starting from 0.
- @first: true if current item is first, else false.
- @last: true if current item is last, else false.
Key values of each array element (e.g., items[].name in example) can be accessed with {{…}} syntax inside {{#each}} statement.
Simple access like {{name}} as in example.
Can also express more explicitly using this keyword like {{this.name}}.

### Convenience Helper Syntax

In addition to basic {{#if}}, {{#unless}}, {{#each}} helpers, Block Maker supports various helper syntax.

| Category     | Helper     | Usage Example                                                                 | Description |
|--------------|------------|-------------------------------------------------------------------------------|-------------|
| Conditionals | and        | {{#if (and property.flagA property.flagB)}} All true {{else}} At least one false {{/if}} | Returns true only if all conditions are true. Logical AND check. E.g., {{and true true}} → true, {{and true false}} → false |
| Conditionals | or         | {{#if (or property.flagA property.flagB)}} At least one true {{else}} All false {{/if}} | Returns true if any condition is true. Logical OR check. E.g., {{or false true}} → true, {{or false false}} → false |
| Conditionals | isNil      | {{#if (isNil property.value)}} No value {{else}} Has value {{/if}}           | Checks if value is null or undefined. E.g., {{isNil null}} → true, {{isNil "hello"}} → false |
| Conditionals | isEmpty    | {{#if (isEmpty property.text)}} Empty {{else}} Has content {{/if}}           | Checks if value is empty. Usable for strings, arrays, objects. E.g., {{isEmpty ""}} → true, {{isEmpty "abc"}} → false |
| Conditionals | eq         | {{#if (eq property.value 5)}} Value is 5 {{else}} Not 5 {{/if}}             | Compares if two values are equal. E.g., {{eq 5 5}} → true, {{eq 5 "5"}} → false |
| Conditionals | gt         | {{#if (gt property.value 10)}} Greater than 10 {{else}} 10 or less {{/if}}  | Checks if left > right. E.g., {{gt 5 3}} → true, {{gt 2 4}} → false |
| Conditionals | gte        | {{#if (gte property.value 10)}} 10 or more {{else}} Less than 10 {{/if}}    | Checks if left >= right. E.g., {{gte 5 5}} → true, {{gte 3 4}} → false |
| Conditionals | lt         | {{#if (lt property.value 10)}} Less than 10 {{else}} 10 or more {{/if}}     | Checks if left < right. E.g., {{lt 2 5}} → true, {{lt 7 3}} → false |
| Conditionals | lte        | {{#if (lte property.value 10)}} 10 or less {{else}} Greater than 10 {{/if}} | Checks if left <= right. E.g., {{lte 3 3}} → true, {{lte 5 2}} → false |
| Conditionals | inRange    | {{#if (inRange property.value 1 10)}} In range {{else}} Out of range {{/if}}| Checks if value is between two numbers. E.g., {{inRange 3 1 5}} → true, {{inRange 6 1 5}} → false |
| Conditionals | startsWith | {{#if (startsWith property.text "Hi")}} Starts with Hi {{else}} Different start {{/if}} | Checks if string starts with specific characters. E.g., {{startsWith "hello" "he"}} → true |
| Conditionals | endsWith   | {{#if (endsWith property.text "ing")}} Ends with ing {{else}} Different end {{/if}} | Checks if string ends with specific characters. E.g., {{endsWith "hello" "lo"}} → true |
| Conditionals | includes   | {{#if (includes property.text "hello")}} Includes 'hello' {{else}} Not included {{/if}} | Checks if string or array includes specific value. E.g., {{includes "apple" "pp"}} → true |
| Number Helpers | ceil     | {{ceil property.value}}                                                      | Ceils number. E.g., {{ceil 4.2}} → 5 |
| Number Helpers | floor    | {{floor property.value}}                                                     | Floors number. E.g., {{floor 4.8}} → 4 |
| Number Helpers | round    | {{round property.value}}                                                     | Rounds number. E.g., {{round 4.6}} → 5 |
| Number Helpers | add      | {{add property.a property.b}}                                                | Adds two numbers. E.g., {{add 2 3}} → 5 |
| Number Helpers | subtract | {{subtract property.total property.used}}                                    | Subtracts right from left. E.g., {{subtract 5 2}} → 3 |
| Number Helpers | multiply | {{multiply property.width property.height}}                                  | Multiplies two numbers. E.g., {{multiply 3 4}} → 12 |
| Number Helpers | divide   | {{divide property.total property.count}}                                     | Divides left by right. E.g., {{divide 10 2}} → 5 |
| Number Helpers | minBy    | {{minBy property.people "age"}}                                              | Finds item with smallest value in array. E.g., {{minBy items "age"}} |
| Number Helpers | maxBy    | {{maxBy property.students "score"}}                                          | Finds item with largest value in array. E.g., {{maxBy items "score"}} |
| Number Helpers | meanBy   | {{meanBy property.scores "value"}}                                           | Calculates average of specific property. E.g., {{meanBy items "score"}} → average |
| Number Helpers | sumBy    | {{sumBy property.items "count"}}                                             | Calculates sum of specific property. E.g., {{sumBy items "price"}} → sum |
| String Helpers | camelCase  | {{camelCase property.text}}                                                | Converts string to camelCase. E.g., {{camelCase "hello world"}} → helloWorld |
| String Helpers | kebabCase  | {{kebabCase property.title}}                                               | Converts to kebab-case. E.g., {{kebabCase "Hello World"}} → hello-world |
| String Helpers | lowerCase  | {{lowerCase property.text}}                                                | Converts to lowercase (with spaces). E.g., {{lowerCase "HELLO WORLD"}} → hello world |
| String Helpers | snakeCase  | {{snakeCase property.text}}                                                | Converts to snake_case. E.g., {{snakeCase "Hello World"}} → hello_world |
| String Helpers | startCase  | {{startCase property.text}}                                                | Capitalizes word starts. E.g., {{startCase "hello world"}} → Hello World |
| String Helpers | upperCase  | {{upperCase property.text}}                                                | Converts to uppercase (with spaces). E.g., {{upperCase "hello world"}} → HELLO WORLD |
| String Helpers | lowerFirst | {{lowerFirst property.word}}                                               | Lowercases first letter. E.g., {{lowerFirst "Hello"}} → hello |
| String Helpers | upperFirst | {{upperFirst property.word}}                                               | Uppercases first letter. E.g., {{upperFirst "hello"}} → Hello |
| String Helpers | toLower    | {{toLower property.text}}                                                  | Converts to lowercase. E.g., {{toLower "HELLO"}} → hello |
| String Helpers | toUpper    | {{toUpper property.text}}                                                  | Converts to uppercase. E.g., {{toUpper "hello"}} → HELLO |
| String Helpers | capitalize | {{capitalize property.text}}                                               | Capitalizes first letter. E.g., {{capitalize "hello"}} → Hello |
| String Helpers | padStart   | {{padStart property.number 4 "0"}}                                         | Pads front to match length. E.g., {{padStart "1" 3 "0"}} → 001 |
| String Helpers | padEnd     | {{padEnd property.code 5 "0"}}                                             | Pads end to match length. E.g., {{padEnd "a" 3 "_"}} → a__ |
| String Helpers | trim       | {{trim property.text}}                                                     | Removes leading/trailing spaces. E.g., {{trim " hello "}} → hello |
| String Helpers | join       | {{join property.items ", "}}                                               | Joins array into string with separator. E.g., {{join property.items ", "}} → a, b, c |
| String Helpers | split      | {{split property.text ","}}                                                | Splits string into array by separator. E.g., {{split property.text ","}} → ["a", "b"] |
| Array Helpers  | first      | {{first property.items}}                                                   | Gets first array value. E.g., {{first property.items}} → first item |
| Array Helpers  | last       | {{last property.items}}                                                    | Gets last array value. E.g., {{last property.items}} → last item |
| Array Helpers  | slice      | {{slice property.items 1 3}}                                               | Slices part of array. E.g., {{slice property.items 1 3}} → from 1st to before 3rd |
| Array Helpers  | size       | {{size property.items}}                                                    | Gets length of array/string/object. E.g., {{size "abc"}} → 3 |
| Array Helpers  | concat     | {{concat property.items property.extra}}                                   | Concatenates values into array. E.g., {{concat property.items property.extra}} → combined array |
| Array Helpers  | orderBy    | {{orderBy property.records "name" "desc"}}                                 | Sorts array. E.g., {{orderBy items "name" "asc"}} |
| Array Helpers  | filter     | {{filter property.items "isActive"}}                                       | Filters matching items. E.g., {{filter property.items "isActive"}} |
| Array Helpers  | reject     | {{reject property.tasks "completed"}}                                      | Filters non-matching items. E.g., {{reject items "isDone"}} |
| Array Helpers  | chunk      | {{chunk property.items 2}}                                                 | Chunks array into 2D array. E.g., {{chunk property.items 2}} → [[a,b],[c,d]] |
| Random Helpers | random     | {{random 0 10}}                                                            | Generates random number in range. E.g., {{random 1 5}} → 3 |
| Random Helpers | shuffle    | {{shuffle property.items}}                                                 | Shuffles array order randomly. E.g., {{shuffle property.items}} → shuffled array |
| Random Helpers | sample     | {{sample property.items}}                                                  | Picks one random item from array. E.g., {{sample property.items}} → random element |
| Random Helpers | sampleSize | {{sampleSize property.items 2}}                                            | Picks specified number randomly. E.g., {{sampleSize property.items 2}} → 2 random items |
| Other Helpers  | range      | {{range 1 6}}                                                              | Creates number range array. E.g., {{range 0 3}} → [0, 1, 2] |
| Other Helpers  | defaultTo  | {{defaultTo property.value "None"}}                                        | Sets default if null/undefined. E.g., {{defaultTo null "Default"}} → Default |
| Type Converters| toInteger  | {{toInteger property.value}}                                               | Converts to integer. E.g., {{toInteger 4.7}} → 4 |
| Type Converters| toNumber   | {{toNumber property.string}}                                               | Converts to number. E.g., {{toNumber "3.14"}} → 3.14 |
| Type Converters| toString   | {{toString property.value}}                                                | Converts to string. E.g., {{toString 123}} → 123 |
| Type Converters| toJSON     | {{toJSON property.data}}                                                   | Converts object/array to JSON string. E.g., {{toJSON property.data}} → {"a":1} |
| Type Converters| fromJSON   | {{fromJSON property.jsonText}}                                             | Converts JSON string to object. E.g., {{fromJSON property.jsonText}} → object |

## Website Major Pages

| Page Name          | Page Identifier (name) | URL Path (path)       |
|--------------------|------------------------|-----------------------|
| Homepage           | HOME                   | /                     |
| Custom             | CUSTOM                 | /:param               |
| Product List (All) | PRODUCT_LIST           | /categories/all       |
| Product List (By Category) | PRODUCT_LIST     | /categories/:param    |
| Product Detail     | PRODUCT_DETAIL         | /products/:param      |
| Cart               | CART                   | /cart                 |
| Checkout           | CHECKOUT               | /checkout             |
| Order Completed    | ORDER_COMPLETED        | /orders/:param/completed |
| Login              | LOGIN                  | /auth/login           |
| Signup             | SIGNUP                 | /auth/signup          |
| Signup Completed   | SIGNUP_COMPLETED       | /auth/signup/completed|
| …                  | …                      | …                     |

List of major pages provided by the website.
There are more pages beyond those listed.
Refer to this when navigating pages in created blocks or composing blocks using <data value="$page" /> syntax.

## Additional Guidance and Example Codes

### When Creating Header/Footer: Menu, Cart, Login/Logout, Search Examples

Example Header Block Code:

**Data Request:**
```html
<data value="$cart" />
<data value="$customer"/>
```

**Style:**
```html
<style>
.header {
  position: relative;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem 2rem;
  background-color: #ffffff;
  box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
  height: 70px;
}
.logo {
  display: flex;
  align-items: center;
}
.logo img {
  height: 40px;
  width: auto;
}
.logo-text {
  margin-left: 10px;
  font-size: 1.5rem;
  font-weight: bold;
  color: #333;
}
.nav-buttons {
  display: flex;
  gap: 4px;
}
.nav-button {
  padding: 4px 8px;
  border: none;
  border-radius: 4px;
  font-size: 0.9rem;
  cursor: pointer;
  transition: all 0.3s ease;
}
.login-btn {
  background-color: #ffffff;
  color: #333;
  border: 1px solid #ddd;
}
.login-btn:hover {
  background-color: #f5f5f5;
}
.logout-btn {
  background-color: #f5f5f5;
  color: #555;
  border: 1px solid #ddd;
}
.logout-btn:hover {
  background-color: #ebebeb;
}
.cart-btn {
  background-color: #20672c;
  color: white;
  position: relative;
}
.cart-btn:hover {
  background-color: #1f561b;
}
.cart-count {
  position: absolute;
  top: -8px;
  right: -8px;
  background-color: #e74c3c;
  color: white;
  font-size: 0.7rem;
  width: 20px;
  height: 20px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
}
.menu {
  display: flex;
  list-style: none;
  padding: 0;
  margin: 0;
  font-family: Arial, sans-serif;
}
.menu-item {
  position: relative;
}
.menu-item > a {
  display: block;
  padding: 10px 15px;
  text-decoration: none;
  color: #333;
  transition: all 0.3s ease;
}
.menu-item > a:hover {
  background-color: #f5f5f5;
  color: #007bff;
}
.submenu {
  list-style: none;
  padding: 0;
  margin: 0;
  position: absolute;
  top: 100%;
  left: 0;
  background-color: white;
  box-shadow: 0 2px 5px rgba(0,0,0,0.1);
  min-width: 200px;
  display: none;
}
.menu-item:hover > .submenu {
  display: block;
}
.submenu .submenu {
  top: 0;
  left: 100%;
}
.submenu .menu-item > a {
  padding: 8px 15px;
}
.search-btn {
  padding: 4px 8px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 0.9rem;
  cursor: pointer;
  transition: all 0.3s ease;
  background-color: #ffffff;
  color: #333;
}
.search-btn:hover {
  background-color: #f5f5f5;
}
.search-container {
  display: flex;
  align-items: center;
  justify-content: center;
  position: absolute;
  top: 100%;
  left: 0;
  right: 0;
  background-color: #ffffff;
  padding: 8px 16px;
  box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
  display: none;
  z-index: 1000;
}
.search-input {
  flex: 1;
  min-width: 300px;
  width: 100%;
  padding: 4px 8px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 1rem;
}
.search-submit {
  padding: 4px 8px;
  border: none;
  border-radius: 4px;
  background-color: #20672c;
  color: white;
  cursor: pointer;
  margin-left: 10px;
  transition: all 0.3s ease;
}
.search-submit:hover {
  background-color: #1f561b;
}
</style>
```

**Template:**
```html
<template>
<header class="header">
<a href="/">
<div class="logo">
<img src='{{ property.logo }}' />
<p class="logo-text">{{ property.title }}</p>
</div>
</a>
<ul class="menu">
{{#each property.menus}}
<li class="menu-item">
{{#if shouldOpenInNewTab}}
<a href="{{link.value}}" target="_blank">{{name}}</a>
{{else}}
<a href="{{link.value}}">{{name}}</a>
{{/if}}
{{#if childMenus.length}}
<ul class="submenu">
{{#each childMenus}}
<li class="menu-item">
{{#if shouldOpenInNewTab}}
<a href="{{link.value}}" target="_blank">{{name}}</a>
{{else}}
<a href="{{link.value}}">{{name}}</a>
{{/if}}
{{#if childMenus.length}}
<ul class="submenu">
{{#each childMenus}}
<li class="menu-item">
{{#if shouldOpenInNewTab}}
<a href="{{link.value}}" target="_blank">{{name}}</a>
{{else}}
<a href="{{link.value}}">{{name}}</a>
{{/if}}
</li>
{{/each}}
</ul>
{{/if}}
</li>
{{/each}}
</ul>
{{/if}}
</li>
{{/each}}
</ul>
<div class="nav-buttons">
<button class="nav-button search-btn">Search</button>
{{#if customer }}
<a href='/my-page/orders' class='nav-button'>My Page</a>
<button class="nav-button logout-btn">Logout</button>
{{else}}
<a href='/auth/login' class="nav-button login-btn">Login</a>
{{/if}}
<a href="/cart" class="nav-button cart-btn">
Cart
<span class="cart-count">{{ cart.count }}</span>
</a>
</div>
<div class="search-container">
<input type="text" class="search-input" placeholder="Enter search term">
<button class="search-submit">Search</button>
</div>
</header>
</template>
```

**JS (Script):**
```html
<script>
const container = bm.container;
container.addEventListener('click', function (event) {
  const target = event.target;
  const searchBtn = target.closest('.search-btn');
  if (searchBtn) {
    const searchContainer = container.querySelector('.search-container');
    const searchInput = container.querySelector('.search-input');
    const isSearchOpen = searchContainer.style.display === 'flex';
    searchContainer.style.display = isSearchOpen ? 'none' : 'flex';
    if (!isSearchOpen) {
      searchInput.focus();
    }
  }
  const searchSubmit = target.closest('.search-submit');
  if (searchSubmit) {
    const searchInput = container.querySelector('.search-input');
    const query = searchInput.value.trim();
    if (query) {
      window.location.href = `/search?query=${encodeURIComponent(query)}`;
    }
  }
});
container.addEventListener('keypress', function (event) {
  if (event.key === 'Enter' && event.target.classList.contains('search-input')) {
    const query = event.target.value.trim();
    if (query) {
      window.location.href = `/search?query=${encodeURIComponent(query)}`;
    }
  }
});
container.addEventListener('click', function (event) {
  const logoutBtn = event.target.closest('.logout-btn');
  if (logoutBtn) {
    bm.do('logout');
  }
});
</script>
```

### When Creating Slide/Gallery: List Examples

Example Slide Block Code using Glide.js:

**Template:**
```html
<template>
<div class="glide" data-block-id="{{id}}">
<div class="glide__track" data-glide-el="track">
<ul class="glide__slides">
{{#each property.slides}}
<li class="glide__slide">
<img src="{{image}}">
</li>
{{/each}}
</ul>
</div>
<div class="glide__arrows" data-glide-el="controls">
<button class="glide__arrow glide__arrow--left" data-glide-dir="<">prev</button>
<button class="glide__arrow glide__arrow--right" data-glide-dir=">">next</button>
</div>
<div class="glide__bullets" data-glide-el="controls[nav]">
{{#each property.slides}}
<button class="glide__bullet" data-glide-dir="{{@index}}"></button>
{{/each}}
</div>
</div>
</template>
```

**JS (Script):**
```html
<script>
const container = bm.container;
const context = bm.context;
function initGlide() {
  const glideId = '[data-block-id="' + context.id + '"]';
  var glide = new Glide(glideId, {
    autoplay: context.property.autoplayInterval,
    animationDuration: context.property.animationDurationRadio,
    hoverpause: false,
    perView: 1
  })
  glide.mount();
}
initGlide();
bm.onContextChange = () => {
  initGlide();
};
</script>
```

### Other Important Notes

**bm.onContextChange Usage**
When using bm.context.property in JS code, the related script must re-execute whenever the user changes setting values in the editor panel. Use bm.onContextChange for this purpose.

**isVisible**
In the editor panel, when a user sets a specific value, you can expose specific editor settings according to that value. When using isVisible in items inside LIST, add [index] after the LIST's id.

**Block ID Usage**
- {{id}}: Use the current Block Maker block's id in CSS, HTML. Especially useful when multiple same blocks on a page.
- bm.context.id: Same as above, but in JS, apply using bm.context.id.

**Prohibited Patterns**
- Do not use DOMContentLoaded or $( document ).ready()

**Text Line Breaks**
To apply line breaks of text entered in textarea by user in editor panel to the block, insert CSS white-space: pre-line;

**External Libraries**
External library codes (slides, etc.) can be applied by putting in common code edit.

**Creating Dividers in Editor Panel**
If you put 2 or more TITLEs in Setting Builder, dividers are automatically inserted from the 2nd TITLE. Useful for organizing complex panels.

## Block Acceptance Criteria: Inspection Checklist

### General Requirements
- Does the block's width not exceed the custom section?
- Does it work well aligned with custom section's width-grid, inner margins, etc.?
- Blocks not position: relative (blocks that must use absolute, fixed, sticky, etc.) are exceptionally allowed
- Are functions sufficiently implemented compared to reference designs?
- Is font-family and font-weight of Theme Settings well applied?
  - Heading text: font-weight: var(--font-weight-heading); font-family: var(--font-family-heading);
  - Body text and buttons: font-weight: var(--font-weight-body); font-family: var(--font-family-body);

### RICH_TEXT
- Active application of RICH_TEXT for text content
- When using property in html/css for RICH_TEXT, must use triple braces ({{{property.id}}})
- Does bold (<strong>) and italic (<i>) work well in RICH_TEXT?

### Button Requirements
- border-radius (0~100px) - Required
- Button background/text/border color - Required
- Hover button background/text/border color - Required
- Button border thickness - Required
- Button text size - Required
- (On link click) Open in new tab setting - Required
- Support text buttons (Only text, underline, icon, etc.) - Only if necessary

### Editor Functionality
- Does it work well when changing setting values in editor?
- When using property in JS, must apply bm.onContextChange
- Does it work well in both desktop and mobile screens in editor?
- Are unit (unit display) and step (minimum adjustment unit) appropriately applied to RANGE?
- Are functions provided by Setting Builder like LINK, MENU, TITLE appropriately used?
- When providing LINK, is open in new tab provided together?
- Is isVisible appropriately applied where needed in editor panel?
- Are all texts in editor panel written in Korean?

### Default Values
- Are defaults appropriately set when adding block?
- Are all default texts written in Korean?

### Multiple Blocks
- Does it work well when multiple same blocks on same page?
- If there is code in common code edit, does it not affect other sections/blocks?
- Is code in common code edit needed for this block separately distinguished?

### Resource Management
- Is bm.onDestroy needed for the block?
- Are timers, events, observers properly cleaned up?

### Header-Specific Requirements
- Does menu visually change in default/hover/active states? Can user set individually?
- Possible to set position: absolute and background transparent?
- Header area must normally expose sections above/below header
- For cart/login/logout/my page/product search, support both English/Korean versions
- Must be able to hide cart/login/logout/my page/product search buttons (individual control)
- Cart count display color also modifiable by user
- Font size adjustment function exposed in header
- Max-width function for container wrapping elements in header (desktop only)

### Footer-Specific Requirements
- For region/currency selection and language selection support
- Domestic shopping mall footers must include required business information
- Business info/Terms of Use/Privacy Policy - Allow user to not use if wanted

---

*Document Date: March 10, 2025, 6:45 PM*
