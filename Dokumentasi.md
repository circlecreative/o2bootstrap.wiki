## Common Usage

### Inclusion

In the header section of php class, use the O2System Bootstrap's component as follows:

```php
use O2System\Bootstrap\Components\{{component}};
```

> Replace `:Component` with O2System Bootstrap Factory Class Name.

#### Example

```php
use O2System\Bootstrap\Components\Header;
```

### Declaration

Inside of the method's block, create new O2System Bootstrap Factory's component instance.

```php
$variable = new {{component}}();
```

#### Example

```php
$myButton = new Header();
```

#### Available O2System Bootstrap Component's Class

Here are a set of components could be used in class instantiate.
For detail description of each components, please see the [component's list](#components-class-list) section or click one of the component below:

| Component's Name | Component's Name | Component's Name |
| ---------------- | ---------------- | ---------------- |
| [Alert](#alert) | [Article](#article) | [Badge](#badge) |
| [Breadcrumb](#breadcrumb) | [Button](#button) | [Calendar](#calendar) |
| [Carousel](#carousel) | [Dropdown](#dropdown) | [Embed](#embed) |
| [Fieldset](#fieldset) | [Form](#form) | [Grid](#grid) |
| [Group](#group) | [Header](#header) | [HTML](#html) |
| [Image](#image) | [Input](#input) | [Jumbotron](#jumbotron) |
| [Label](#label) | [Link](#link) | [Lists](#lists) |
| [Media](#media) | [Modal](#modal) | [Nav](#nav) |
| [Navbar](#navbar) | [Pager](#pager) | [Pagination](#pagination) |
| [Panel](#panel) | [Progress](#progress) | [Slide](#slide) |
| [Table](#table) | [Tabs](#tabs) | [Tag](#tag) |
| [Thumbnail](#thumbnail) | [Toolbar](#toolbar) | [Well](#well) |

### Modifying

All components declared would be in the original shape as Bootstrap's does including its attributes.
To modify the component, O2System Bootstrap Factory uses some methods attached to the declared component's instance.

#### Example

```php
// Declare header instance
$myHeader = new Header();

// Modify its title and subtext
$myHeader->setTitle('My Header');
$myHeader->setSubtext( 'My Header Subtext' );
```

Please refer to available methods list for each components used.

## Components Class List

### Alert

O2System Bootstrap Factory has four kinds of alert; **success**, **info**, **warning**, and **danger**.

#### Basic Usage

```php
$alert = new Alert($content, $type);
```

##### Parameter

| Variable | Type | Requirement | Description |
| ---- | ---- | ---- | ---- |
| `$content` | `string` | **Required** | *the text content of the alert* |
| `$type` | `string` | **Required** | *the alert type, valid values are:* <br />`"danger"`*,* `"info"`*,* `"success"`*, and* `"warning"`*,* |

##### Basic Example
```php
<?php
use O2System\Bootstrap\Components\Alert;
...
$alertSuccess = new Alert('This is an example of success alert', 'success');
...
```

#### Advanced Usage

This component could be manipulated using built in methods created in the class.

##### Advanced Example

```php
<?php
use O2System\Bootstrap\Components\Alert;
...
$alertSuccess = new Alert('This is an example of success alert', 'success');

//set a title using setTitle() method
$alertSuccess->setTitle('This is a title', 'h2');
...
```

##### Built In Method
Below is a set of method could be used to manipulate the basic usage of this component:

| Method's Name | Parameter | Param. Requirement | Description |
| ---------------- | ----------- | --------- | ----------- |
| `__clone()` | - | - | *to duplicate current allert with current configurations* |
| `isDismissible()` | - | - | *to check if the alert is dismissable* |
| `setTitle($title)` | `string $title` | **Required** | *to set alert's title* |

### Article
*Not yet available for current stable release*

### Badge

Badge is numerical indicators of how many items are associated with a link. 
It is used to easily highlight new or unread items by adding a `<span class="badge">` to some other components.

#### Usage

```php
use O2System\Bootstrap\Components\Badge;
...
$badge = new Badge();
...
```
#### Basic Usage

```php
$alert = new Badge($count, $component);
```

##### Parameter

| Variable | Type | Requirement | Description |
| ---- | ---- | ---- | ---- |
| `$count` | `integer` | **Required** | *the number wants to be displayed in the badge* |
| `$component` | `object` | **Required** | *the component where the badge is appeared* |

##### Basic Example
```php
<?php
use O2System\Bootstrap\Components\Alert;
use O2System\Bootstrap\Components\Link;
...
//create a badge for a link
$badge = new Badge(40, Link( 'My Link', 'http://myurl.com' ));
...
```

#### Advanced Usage

This component could be manipulated using built in methods created in the class.

##### Advanced Example

```php
<?php
use O2System\Bootstrap\Components\Alert;
use O2System\Bootstrap\Components\Link;
...
$badge = new Badge(30, Link('My Link', '#'));

// set badge value which will update the badge's count to 20
$badge->setValue(20);
...
```

##### Built In Method
Below is a set of method could be used to manipulate the basic usage of this component:

| Method's Name | Parameter | Param. Requirement | Description |
| ---------------- | ----------- | --------- | ----------- |
| `setValue($count)` | `integer $count` | **Required** | *to set value of the badge* |
| `setContainer($component)` | `string $component` | **Required** | *to set a component to where the badge should appear* |




### Breadcrumbs

Breadcrumb indicates the current page's location within a navigational hierarchy.

#### Usage

```php
use O2System\Bootstrap\Components\Breadcrumbs;
...
$breadcrumbs = new Breadcrumbs();
...
```

### Button

Generating a bootstrap styled button.

#### Usage

```php
use O2System\Bootstrap\Components\Button;
...
$button = new Button();
...
```

### Calendar

*Not yet available for current stable release*

### Carousel

Carousel class is a class to create a component for cycling through elements, like a carousel (slideshow).

#### Usage

```php
use O2System\Bootstrap\Components\Carousel;
...
$carousel = new Carousel();
...
```

### Dropdown

A dropdown is a menu which is toggleable that allows the user to choose one value from a predefined list.

#### Usage

```php
use O2System\Bootstrap\Components\Dropdown;
...
$dropdown = new Dropdown();
...
```

### Embed

Embed is a class which make it possible for browsers to determine video or slideshow dimensions based on the width of their containing block by creating an intrinsic ratio that will properly scale on any device.

#### Usage

```php
use O2System\Bootstrap\Components\Embed;
...
$embed = new Embed();
...
```

### Fieldset

Fieldset is used to group related elements in a form and draws a box around the related elements.

#### Usage

```php
use O2System\Bootstrap\Components\Fieldset;
...
$fieldset = new Fieldset();
...
```

### Form

Form is a component that allows a user to enter data that is sent to a server for processing.

#### Usage

```php
use O2System\Bootstrap\Components\Form;
...
$form = new Form();
...
```

### Grid

Grid is used for creating page layouts through a series of rows and columns that house the content.

#### Usage

```php
use O2System\Bootstrap\Components\Grid;
...
$grid = new Grid();
...
```

### Group

Group is a component which collect a series of other components all together into a div block.

#### Usage

```php
use O2System\Bootstrap\Components\Group;
...
$group = new Group();
...
```

### Header

Header is A simple shell for an h1 to appropriately space out and segment sections of content on a page.

#### Usage

```php
use O2System\Bootstrap\Components\Header;
...
$header = new Header();
...
```

### HTML

*Not yet available for current stable release*

### Image

Image is a component to wrap an image file.

#### Usage

```php
use O2System\Bootstrap\Components\Image;
...
$image = new Image();
...
```

### Input

Input is a text field where user could insert short occurrence of text to be processed within a form.

#### Usage
```php
use O2System\Bootstrap\Components\Input;
...
$input = new Input();
...
```

### Jumbotron

Jumbotron is a lightweight, flexible component that can optionally extend the entire viewport to showcase key content of a site.

#### Usage

```php
use O2System\Bootstrap\Components\Jumbotron;
...
$jumbotron = new Jumbotron();
...
```

### Label

Label is a text component which explains an text field component, for example input or textarea, but not limited to be used with other components.

#### Usage

```php
use O2System\Bootstrap\Components\Label;
...
$label = new Label();
...
```

### Link

Link is a hyperlinks which could be clicked to jump to another document or point of anchor within the same document.

#### Usage

```php
use O2System\Bootstrap\Components\Link;
...
$link = new Link();
...
```

### Lists

List is a component that wrapped items into an ordered or unordered list.

#### Usage

```php
use O2System\Bootstrap\Components\Lists;
...
$lists = new Lists();
...
```

### Media

Media component is an abstract element used as the basis for building more complex and repetitive media objects (like video, music, etc).

#### Usage

```php
use O2System\Bootstrap\Components\Media;
...
$media = new Media();
...
```

### Modal

*Not yet available for current stable release.*

### Nav

Navs available in Bootstrap have shared markup, starting with the base .nav class, as well as shared states.

#### Usage

```php
use O2System\Bootstrap\Components\Nav;
...
$nav = new Nav();
...
```

### Navbar

Navbar is a navigation header that is placed at the top of the page.

#### Usage

```php
use O2System\Bootstrap\Components\Navbar;
...
$navbar = new Navbar();
...
```

### Pager

Pager is a form of pagination and provides previous and next buttons but has more advanced features than [Pagination](#pagination) component.

#### Usage

```php
use O2System\Bootstrap\Components\Pager;
...
$pager = new Pager();
...
```

### Pagination

Pagination provides pagination links for a site or app with the multi-page pagination component, or the simpler [Pager](#pager) alternative.

#### Usage

```php
use O2System\Bootstrap\Components\Pagination;
...
$pagination = new Pagination();
...
```

### Panel

Panel is a boxed component consists of header, body and footer section. Panel is useful to put components into a box which is easy to be read.

#### Usage

```php
use O2System\Bootstrap\Components\Panel;
...
$panel = new Panel();
...
```

### Progress

Progress provides up-to-date feedback on the progress of a workflow or action with simple yet flexible bars.

#### Usage

```php
use O2System\Bootstrap\Components\Progress;
...
$progress = new Progress();
...
```

### Slide

Slide provides more advanced functionality than what Carousel component has. Decription, caption, link, and content might be modified based on the need.

#### Usage
```php
use O2System\Bootstrap\Components\Slide;
...
$slide = new Slide();
...
```

### Table

Class Table provides bootstrap styled table.

#### Usage

```php
use O2System\Bootstrap\Components\Table;
...
$table = new Table();
...
```

### Tabs

Tabs is a small flap or strip of material attached to or projecting from something, used to hold or manipulate it, or for identification and information.

#### Usage

```php
use O2System\Bootstrap\Components\Tabs;
...
$tabs = new Tabs();
...
```

### Tag

Tag provides most of HTML tags available to be used with the other components. Attributes might be inserted as well.

#### Usage 

```php
use O2System\Bootstrap\Components\Tag;
...
$tag = new Tag();
...
```

### Thumbnail

Thumbnail is a smaller sized image previewing the real sized image.

#### Usage 

```php
use O2System\Bootstrap\Components\Thumbnail;
...
$thumbnail = new Thumbnail();
...
```

### Toolbar

Toolbar combines set of button group into button toolbar for more complex component.

#### Usage

```php
use O2System\Bootstrap\Components\Toolbar;
...
$toolbar = new Toolbar();
...
```

### Well

Well component gives a simple effect on an element with an inset effect.

#### Usage

```php
use O2System\Bootstrap\Components\Well;
...
$well = new Well();
...
```

## Interface

Besides the usage of basic method listed above, the components could be modified using the methods provided in the Interface classes listed below.

The interface has already been declared inside every component's class based on the need. Not every interface class is loaded. Therefore the usage of interface method must apply to what interface class declared in the component's class.

#### Example

```php

<?php

// import the needed class
use O2System\Bootstrap\Components\Header;

class Example
{
    // instantiate the component
    $header    = new Header();

    // use the method taken from the FactoryInterface 
    // which already declared in the Header component's class
    $header->getAttributes();
    ...
}
```

### Interface Class and Methods List

Below is the interface available for the current stable release:

#### Alignment Interface

This Class is used by this Component class:

[Group](#group), [Label](#label), [Link](#link), [Lists](#lists), [Tag](#tag), and [Toolbar](#toolbar).

##### Methods Available

| Method | Parameters | Description |
| ------- | ---------- | ----------- |
| `alignLeft()` | - | *to make the left alignment type to the paragraph* |
| `alignRight()` | - | *to make the right alignment type to the paragraph* |
| `pullLeft()` | - | *to pull the text block to the left* |
| `pullRight()` | - | * to pull the text block to the right* |
| `setPullClassPrefix($prefix)` | `$prefix`<br />`string:enum["left","right"]` <br />*required* | *to define the prefix to be used with the pull type of the text block* |
| `textCenter()` | - | *to add attribute class *`text-center` *to the tag* |
| `textJustify()` | - | *to add attribute class *`text-justify` *to the tag* |
| `textLeft()` | - | *to add attribute class *`text-left` *to the tag* |
| `textRight()` | - |  *to add attribute class *`text-right` *to the tag*  |

---

#### Content Interface

This Class is used by this Component class:

[Alert](#alert), [HTML](#html), [Navbar](#navbar), [Panel](#panel), [Tag](#tag), and [Well](#well). 

##### Methods Available

| Method | Parameters | Description |
| ------- | ---------- | ----------- |
| `prependContent($content)` | `$content`<br />`string`<br />*required* | *to append the content provided in the parameter for the component* |
| `prependContent($content)` | `$content`<br />`string`<br />*required* | *to prepend the content provided in the parameter for the component* | 
| `resetContent()` | - | *to clear the current content set for the component* |
| `setContent($content)` | `$content`<br />`string`<br />*required* | *to set the content provided in the parameter for the component* |

---

#### Contextual Interface

This Class is used by this Component class:

[Alert](#alert), [Button](#button), [Label](#label), [Panel](#panel), and [Progress](#progress). 

##### Methods Available

| Method | Parameters | Description |
| ------- | ---------- | ----------- |
| `isDanger()` | - | *to check if current context used in the component is* `danger` |
| `isDefault()` | - | *to check if current context used in the component is* `default` |
| `isInfo()` | - | *to check if current context used in the component is* `info` |
| `isPrimary()` | - | *to check if current context used in the component is* `primary` |
| `isSuccess()` | - | *to check if current context used in the component is* `success` |
| `isWarning()` | - | *to check if current context used in the component is* `warning`
| `setContextualClassPrefix($prefix)` | `$prefix`<br />`string:enum["left","right"]` <br />*required* | *to define the prefix to be used with the contextual class* |

---

#### Factory Interface 

This Class is used by this Component class:

[Alert](#alert), [Badge](#badge), [Button](#button), [Carousel](#carousel), [Embed](#embed), [Form](#form), [Grid](#grid), [Group](#group), [Header](#header), [HTML](#html),  [Image](#image), [Input](#input), [Jumbotron](#jumbotron), [Label](#label), [Lists](#lists), [Media](#media), [Navbar](#navbar), [Pager](#pager), [Panel](#panel), [Progress](#progress), [Slide](#slide), [Table](#table), [Tabs](#tabs), [Tag](#tag), [Thumbnail](#thumbnail), [Toolbar](#toolbar), and [Well](#well). 

##### Methods Available

| Method | Parameters | Description |
| ------- | ---------- | ----------- |
| `addAttribute($attr, $value)` | `$attr` <br />`string` <br />*attribute name, required* <hr /> `$value` <br />`string` <br />*attribute value, required*  | *to add attributes to be used by a component* |
| `addAttributes($attrs)` | `$attrs` <br />`array` <br />*required* | *to add attributes to be used by a component* |
|  `addClasses($classes)` |  `$classes` <br />`array` <br />*required* | *to add class names to be used by a component* |
|  `getAttribute($attr)` |  `$attr` <br />`string` <br />*attribute name, required* | *to get all class names used by a component* |
| `getAttributes()` | - | *to get all attributes used by a component* |
| `getClass()` | - | *to get all class names used by a component* |
| `hasAttribute($attr)` | `$attr` <br />`string` <br />*required* | *to check if current component has an attribute defined in the parameter given* |
| `removeAttribute($attr)` | `$attr` <br />`string` <br />*attribute name, required* | *to remove single attribute used by a component* |
| `removeAttributes($attrs)` | `$attrs` <br />`array` <br />*attribute names, required* | *to add attributes to be used by a component* |
| `removeClass($class)` | `$class` <br />`string` <br />*required* <br />*comma delimiter* | *to remove class name used by a component* |
| `removeClasses($classes)` | `$classes` <br />`array` <br />*required* | *to remove class names used by a component* |
| `setClass($class)` |  `$class` <br />`string` <br />*required* <br />*comma delimiter*  | *to set the class name to be used by a component* |

---

#### Icon Interface 

This Class is used by this Component class:

[Button](#button), [Label](#label), and [Nav](#nav). 

##### Methods Available

| Method | Parameters | Description |
| ------- | ---------- | ----------- |
| `setIcon($class)` | `$icon` <br />`object` <br />*required* | *to set an icon to be used by a component* |

---

#### Items Interface

This Class is used by this Component class:

[Carousel](#carousel), [Fieldset](#fieldset), [Grid](#grid), [Group](#group), [Lists](#lists), and [Toolbar](#toolbar). 

##### Methods Available

| Method | Parameters | Description |
| ------- | ---------- | ----------- |
| `addItems($items)` | `$items` <br />`array` <br />*list's items, required* | *to add items to be used by a List component* |
| `addItem($item)` | `$item` <br />`object` <br />*required* | *to add an item to an existed List Component* |
| `addLists($list)` | `$list` <br />`object` <br />*required* | *to add a* [Lists](#lists) *object to be used by a List component* |
| `isEmpty()` | - | *to check if a List component is currently has empty items* |
| `setItemsMap($map)` | `$map` <br />`object` <br />*required* | *to set a map to be used by a List componnent* |
| `setNumRows($rows)` | `$rows` <br />`integer` <br />*required* | *to set a number of rows to be used by a List componnent* |
| `setNumPerRows($num)` | `$num` <br />`integer` <br />*required* | *to set a number of rows to be displayed in a List componnent* |

---

#### Label Interface

This Class is used by this Component class:

[Button](#button). 

##### Methods Available

| Method | Parameters | Description |
| ------- | ---------- | ----------- |
| `appendLabel($label)` | `$label` <br />`string` <br />*required* | *to append a label to currently existed label used by a componnent* |
| `prependLabel($label)` | `$label` <br />`string` <br />*required* | *to prepend a label to currently existed label used by a componnent* |
| `resetLabel()` | - | *to reset the label which is currently used by a componnent* |
| `setLabel($label)` | `$label` <br />`string` <br />*required* | *to set a label to be used by a componnent* |

---

#### Printable Interface

This Class is used by this Component class:

[Alert](#alert), [Badge](#badge), [Group](#group), [Label](#label), [Lists](#lists), [Tag](#tag), and [Toolbar](#toolbar). 

##### Methods Available

| Method | Parameters | Description |
| ------- | ---------- | ----------- |
| `isPrintHidden()` | - | *to add class attribute with value* `hidden-print` *to a component* |
| `isPrintVisible()` | - |  *to add class attribute with value* `visible-print` *to a component*  |

---

#### Responsive Interface

This Class is used by this Component class:

[Badge](#badge), [Group](#group), [Label](#label), [Link](#link), [Lists](#lists), [Tag](#tag), and [Toolbar](#toolbar). 

##### Methods Available

| Method | Parameters | Description |
| ------- | ---------- | ----------- |
| `isLargeHidden()` | - | *to add class attribute with value* `hidden-lg` *to a component* |
| `isLargeVisible()` | - | *to add class attribute with value* `visible-lg` *to a component* |
| `isMediumHidden()` | - | *to add class attribute with value* `hidden-md` *to a component* |
| `isMediumVisible()` | - | *to add class attribute with value* `visible-md` *to a component* |
| `isSmallHidden()` | - | *to add class attribute with value* `hidden-sm` *to a component* |
| `isSmallVisible()` | - | *to add class attribute with value* `visible-sm` *to a component* |
| `isXsmallHidden()` | - | *to add class attribute with value* `hidden-xs` *to a component* |
| `isXsmallVisible()` | - | *to add class attribute with value* `visible-xs` *to a component* |

---

#### Size Interface

This Class is used by this Component class:

[Button](#button), [Group](#group), [Label](#label), [Lists](#lists), and [Well](#well). 

##### Methods Available

| Method | Parameters | Description |
| ------- | ---------- | ----------- |
| `isTiny()` | - | *to add class attribute with value* `prefix-xs` *to a component* |
| `isSmall()` | - | *to add class attribute with value* `prefix-sm` *to a component* |
| `isMedium()` | - | *to add class attribute with value* `prefix-md` *to a component* |
| `isLarge()` | - | *to add class attribute with value* `prefix-lg` *to a component* |
| `setSizeClasFactorysPrefix($prefix)` | `$prefix`<br />`string` <br />*required* | *to define the prefix to be used with the Size class* |

---

#### Typography Interface

This Class is used by this Component class:

[Badge](#badge), [Label](#label), [Link](#link), and [Tag](#tag). 

##### Methods Available

| Method | Parameters | Description |
| ------- | ---------- | ----------- |
| `textCapitalize()` | - | *to add class attribute with value* `text-capitalize` *to a component* |
| `textDanger()` | - | *to add class attribute with value* `text-danger` *to a component* |
| `textLowerCase()` | - | *to add class attribute with value* `text-lowercase` *to a component* |
| `textMuted()` | - | *to add class attribute with value* `text-muted` *to a component* |
| `textPrimary()` | - | *to add class attribute with value* `text-primary` *to a component* |
| `textSmall()` | - | *to add class attribute with value* `text-small` *to a component* |
| `textSuccess()` | - | *to add class attribute with value* `text-success` *to a component* |
| `textUpperCase()` | - | *to add class attribute with value* `text-uppercase` *to a component* |
| `textWarning()` | - | *to add class attribute with value* `text-warning` *to a component* |
