GwtBootstrap3 helps you build responsive applications that work across devices using the same syntax of Google's Web Toolkit. Write your application in Java with structured XML, with the convenience of reaching users on Desktops, Tablets and Mobile phones.

GwtBootstrap3's widgets are designed to mimic the HTML structure of Bootstrap UI
elements as best as possible while not introducing another layer of abstraction.
While this might result in a bit more typing, it offers greater flexibility
and reusability of components. It is relatively easy to translate
Bootstrap's [HTML code](http://getbootstrap.com/components/) into UiBinder XML.

For example a button drop-down is implemented in UiBinder XML like:

```xml
<b:ButtonGroup>
    <b:Button toggle="DROPDOWN">Test</b:Button>
    <b:DropDownMenu>
        <b:AnchorListItem>Item 1</b:AnchorListItem>
        <b:AnchorListItem>Item 2</b:AnchorListItem>
        <b:AnchorListItem>Item 3</b:AnchorListItem>
        <b:Divider/>
        <b:AnchorListItem>Item 4</b:AnchorListItem>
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