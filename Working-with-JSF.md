# JSF

## Display an element only in dev mode

```xhtml
<h:panelGroup rendered="#{facesContext.isProjectStage('Development')}">
  <h:outputText value="Development stage"></h:outputText>
</h:panelGroup>
```

## How to add Fonts

- Put fonts to: ```\src\main\webapp\fonts```
- Put CSS file to: ```\src\main\webapp\resources\css\fonts```
- Link font files in CSS file with:
```
src: url('../fonts/my-font.css');
```
- Reference CSS File with:
```
<h:outputStylesheet library="css/fonts" name="my-font.css" />
```

## Reference Images in CSS Files

Image:

```
src\main\webapp\resources\images\chalkboard.png
```

Example:

```css
.chalkboard-background {
  background-image: url("#{resource['images:chalkboard.png']}");
}
```

Link: [Background url path in a jsf template](http://stackoverflow.com/a/12176401/451634)