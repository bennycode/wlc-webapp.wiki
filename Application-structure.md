## Saving an entity

Der "PlaylistController" speichert eine Entität über den "BaseController". Der "BaseController" nutzt zum Speichern den "BaseService". Der "BaseService" validiert dann vor dem Speichern die Entität, leert den Cache und speichert die Entität über das Repository.

## ComponentFactory

Die "ComponentFactory" erstellt Komponenten, deren Werte über eine "Value Expression" gebunden wird. Eine "Value Expression" sieht wie folgt aus: "#{playlistController.item.creator}".