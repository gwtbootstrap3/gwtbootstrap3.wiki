If you want to use a Custom Bootstrap v3 Theme from websites like [wrapbootstrap](https://wrapbootstrap.com/) its super easy.

* Inherit GWTBootstrap3 module like normal
* Download the theme that you want (make sure that it is Bootstrap v3 compatible (** Will not work with Bootstrap v2.x.x themes **)
* Put the CSS files and any needed JS files into the public folder or create a resources folder for these files
* Link this file as "public" in your *.gwt.xml
* After the inhert of GWTBoostrap3 module, put stylesheet linkers for these CSS/JS files

With the inheritance of CSS, the stylesheet that was added last will be the priority. Hence this will override the default theme.

If you have any questions, please refer to the Google Group above.

```xml
<module>
    <inherits name="org.gwtbootstrap3.GwtBootstrap3"/>

    <public path='resource'>
        <include name='css/*.css'/>
        <include name='js/*.js'/>
    </public>

    <stylesheet src='css/theme.css'/>
</module>
```

Then in your entry point, make sure to inject any custom theme JS that you may have with

``` java
ScriptInjector.fromString(CUSTOM_THEME_JS_RESOURCE.getText()).setWindow(ScriptInjector.TOP_WINDOW).inject();
```

# Disabling default theme

If for some reason you need to completely disable the serving of the internal Bootstrap CSS, simply inherit the `GwtBootstrap3NoTheme` module instead of `GwtBootstrap3`.

```xml
<module>
    <inherits name="org.gwtbootstrap3.GwtBootstrap3NoTheme"/>
    ...
</module>
```

# Using a CDN for Resources

If for some reason you need to completely serve the JS/CSS for your project from CDNs, simply inherit the `GwtBootstrap3CDN` module instead of `GwtBootstrap3`.

```xml
<module>
    <inherits name="org.gwtbootstrap3.GwtBootstrap3CDN"/>
    ...
</module>
```