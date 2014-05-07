Add the dependency to your Maven POM:

```xml
<dependency>
    <groupId>org.gwtbootstrap3</groupId>
    <artifactId>gwtbootstrap3</artifactId>
    <version>0.6</version>
    <scope>provided</scope>
</dependency>
```

or if you want to use the snapshot release:

**NOTE** If you are using the 0.7-SNAPSHOT release and up, GWT 2.6+ will be required!!

```xml
<dependency>
    <groupId>org.gwtbootstrap3</groupId>
    <artifactId>gwtbootstrap3</artifactId>
    <version>0.7-SNAPSHOT</version>
    <scope>provided</scope>
</dependency>
```

In order to use snapshot releases you also need to add the Sonatype snapshots
repository to your POM:

```xml
<repositories>
    <repository>
        <id>sonatype-nexus-snapshots</id>
        <url>http://oss.sonatype.org/content/repositories/snapshots</url>
        <snapshots>
            <enabled>true</enabled>
        </snapshots>
        <releases>
            <enabled>false</enabled>
        </releases>
    </repository>
</repositories>
```

Inherit the GwtBootstrap3 module in your GWT module:

```xml
<module>
    <inherits name="org.gwtbootstrap3.GwtBootstrap3"/>
    ...
</module>
```

Make sure to add the `<inherits>` **before** your `<entry-point>` entry or else required dependencies will not be available in time.

If you want to use the Bootstrap 2 "look-alike" theme inherit `GwtBootstrap3Theme` instead of `GwtBootstrap3`.

Don't inherit GWT's default styles or any other styles because Bootstrap brings its own styles which are provided by the GwtBootstrap3 module.

Use the widgets in your UiBinder XML:

```xml
<ui:UiBinder xmlns:ui="urn:ui:com.google.gwt.uibinder"
             xmlns:g="urn:import:com.google.gwt.user.client.ui"
             xmlns:b="urn:import:org.gwtbootstrap3.client.ui">

    <b:Container>
        <b:PageHeader>Yay buttons!</b:PageHeader>

        <b:Button>Some button</b:Button>
        <b:Button type="DANGER" size="LARGE">Dangerous button</b:Button>
    </b:Container>

</ui:UiBinder>
```

or create them in code if that's what you prefer.

**Tip:** GwtBootstrap3's styles and widgets, especially the fluid grid system, work best when using the "classic" [panels](http://www.gwtproject.org/doc/latest/DevGuideUiPanels.html) throughout your application and **not** the absolute positioned layout panels introduced in GWT 2.0.