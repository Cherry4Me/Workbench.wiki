# Strucktures

## Clazz
Ein von der Technologie getrennte repräsentation.
- Mapper
- DTO
- Getter and Setter
- Filter
- Entity
- Rest
- JDoc
- Rest Call Java/js
- Event js/java?
- html

#### Clazz Interface
- path and/or id

#### ClazzManager Interface
- getClazzName
- findClazzes
- readClazz
- writeClazz

#### Elements To Build Clazz:
- Fields
- Methods
- Lamda

## Pattern
Konzept mit clazz als start Punkt.
- ClazzEditor
- Funktion/Mapper Editor
- Rest Editor
- Wo Editor
- Filter Editor
- Comperator Editor
- Filter Editor
- JDoc Editor
- Ui builder
- Js-Event Manager
- Js-Rest-Call Mapper
- Stream Builder
- Table Editor

#### Pattern Interface
- path and/or id

#### PatternManager Interface
- getPatternName
- findPattern
- writePattern
- isPatternStartableForClazz
- getUrl


#### interpreter:
- ClazzInterpreter
- Mapper
- CallChain
- Sorter
- ChainCreator
- Query builder
- table/list

## System
Konzept mit gültig für das ganze Projekt.
- ERM
- InterfaceFinder
- Clazz2File
- Dependency
- Versions Verwaltung
- Deploy Manager
- JDoc Manager
- Monitoring
- Codequalität
- Konfiguration Editor
- Build Editor/Docker Image?
- Unit Test Monitor
- DB-Tables 2 Entity

#### System Interface
- getUrl
- start

## Domain
Ermögliglicht das verwalten von Projekt übgergreifenden Konzepten.
- Top level Dependency Manager
- Konfiguration Manager
- Umgebungs Manager
- Projekt Manager
- DB Manager
- Top level Monitor
- versions Manager
- Projekt builder
- Top level Documentation

# Workbench meta
- Technologie Stack builder
- Technologie Shop
- Domain installer/setup



