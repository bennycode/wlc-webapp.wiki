![](https://dl.dropboxusercontent.com/u/74217418/we-love-coding/webapp-structure/overview.png)

## How to add additional properties

- Add property to Entity (don't forget Setter & Getter!)
- Add property to FormModel (in PROPERTY_ORDER and switch-case)
- Add default values in EntityController
- Add property translation to backend.properties file
- Update property in SQL script
- Set persistence.xml in test und production environment to "drop and create"
- Run "Clean & Build" on the project
- Run the project

## Saving an entity

Der "PlaylistController" speichert eine Entität über den "BaseController". Der "BaseController" nutzt zum Speichern den "BaseService". Der "BaseService" validiert dann vor dem Speichern die Entität, leert den Cache und speichert die Entität über das Repository.

## ComponentFactory

Die "ComponentFactory" erstellt Komponenten, deren Werte über eine "Value Expression" gebunden wird. Eine "Value Expression" sieht wie folgt aus: "#{playlistController.item.creator}".