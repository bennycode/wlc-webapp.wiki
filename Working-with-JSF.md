# JSF

## Lessons learned

- Avoid using component bindings to a bean that has session scope
- Never assign FacesContext as instance variable of a view/session/application scoped managed bean, because the FacesContext instance is request scoped 
- [h:commandButton is not working](http://stackoverflow.com/a/2120183/451634)

## Links
- [How to do 10 Common Tasks in JSF 2.0](http://java.dzone.com/articles/how-do-10-common-tasks-jsf-20)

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

## Creating a redirect ##

### With h:commandLink ###

```xhtml
<h:form>
  <h:commandLink 
    action="#{loginBean.logout}" 
    value="Logout" 
  />
</h:form>
```

```java
public String logout() {
  return "/login.xhtml";
}
```

### With HTML ###

```xhtml
<a href="#{loginBean.logout}">Logout</a>
```

```java
public void logout() {
  FacesContext facesContext = FacesContext.getCurrentInstance();
  try {
    facesContext.getExternalContext().redirect("/login.xhtml");
  } catch (IOException ex) { ... }
}
```

or

```java
public String logout() {
  FacesContext facesContext = FacesContext.getCurrentInstance();
  String url = facesContext.getExternalContext().getRequestContextPath() + "/login.xhtml";
  return url;
}
```