# JSF

## Display an element only in development stage

```xhtml
<h:panelGroup rendered="#{facesContext.isProjectStage('Development')}">
  <h:outputText value="Development stage"></h:outputText>
</h:panelGroup>
```