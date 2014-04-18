# Relationship between raw Bootstrap components and GWT widgets 

GwtBootstrap's widgets are designed to mimick the HTML structure of Bootstrap UI
elements as best as possible while not introducing another layer of abstraction.
While this might result in a bit more typing it also offers greater flexibility
and reusability of components. Thus it should be relatively easy to translate
Bootstrap's [HTML code](http://getbootstrap.com/components/) into UiBinder XML.

For example a button dropdown is implemented in UiBinder XML like:

```xml
<b:ButtonGroup>
    <b:Button toggle="DROPDOWN">Test</b:Button>
    <b:DropDownMenu>
        <b:ListItem>Item 1</b:ListItem>
        <b:ListItem>Item 2</b:ListItem>
        <b:ListItem>Item 3</b:ListItem>
        <b:Divider/>
        <b:ListItem>Item 4</b:ListItem>
    </b:DropDownMenu>
</b:ButtonGroup>
```

Compare this to the HTML version:

```html
<div class="btn-group">
    <button type="button" class="btn btn-default dropdown-toggle" data-toggle="dropdown">
        Test <span class="caret"></span>
    </button>
    <ul class="dropdown-menu">
        <li><a href="#">Item 1</a></li>
        <li><a href="#">Item 2</a></li>
        <li><a href="#">Item 3</a></li>
        <li class="divider"></li>
        <li><a href="#">Item 4</a></li>
    </ul>
</div>
```