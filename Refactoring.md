## Java

``` java
if (property.isReadOnly()) {
  menu.setReadonly(true);
}
```

:arrow_down:

``` java
menu.setReadonly(property.isReadOnly());
```

## JSF

### Turn 'h:graphicImage' into 'div'

Ausgangslage:

```xhtml
<a href="#{index.link_itunes}" target="_blank">
  <h:graphicImage 
    width="152" 	
    height="45"     
    name="/images/badges/apple/apple-app-store-135-40.svg" 
  />
</a>
```

Refactoring:

```xhtml
<a href="#{index.link_itunes}" 
   class="app-badge itunes"
   target="_blank">
</a>	
```

```less
.app-badge {
  display: inline-block;
  &.itunes {
    width: 152px;
	height: 45px;	
    background-image: url("#{resource['images/badges/apple:apple-app-store-135-40.svg']}");
  }
}
```