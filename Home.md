An archetype is an Maven project templating toolkit offering original pattern/model from which all other “things" of the same kind are made.

In this perspective, ```entando-archetypes``` project provides patterns to kickstart your basic Entando portal development and components.

```entando-archetypes``` provides the archetypes of _bundle_ for _content type_, _theme_, _widget_, of _plugin_, of _generic Entando portal_, and of _Entando portal_ based on _Boostrap_.

An Maven project is characterized by:
* _a groupId_ is generally unique amongst an organization or a project
* _artifactId_ is generally the name that the project is known by
* _version_ is the version of the project

Maven will ask these to you in three steps. Finally, Maven will ask you the package structure for your code.

The Entando archetypes project includes the following modules:

1. **bundle-content-type** provides the archetype of content type's bundle. It is characterized by:
 1. _a groupId_ -> _org.entando.entando_
 2. _artifactId_ -> _entando-archetype-bundle-content_ 
   
2. **bundle-theme** provides the archetype of theme's bundle. It is characterized by:
  1. _a groupId_  -> _org.entando.entando_
  2. _artifactId_ -> _entando-archetype-bundle-theme-generic_   

3. **bundle-widget** provides the archetype of widget's bundle. It is characterized by:
  1. _a groupId_  -> _org.entando.entando_
  2. _artifactId_ -> _entando-archetype-bundle-widget-generic_  

4. **plugin** provides the archetype for plugin. It is characterized by:
  1. _a groupId_  -> _org.entando.entando_
  2. _artifactId_ -> _entando-archetype-plugin-generic_ 

5. **portal-bootstrap** provides the archetype for basic Entando portal based on Bootstrap. It is characterized by:
  1. _a groupId_  -> _org.entando.entando_
  2. _artifactId_ -> _entando-archetype-portal-bootstrap_ 

6. **portal-generic** provides the archetype for generic Entando portal. It is characterized by:
  1. _a groupId_  -> _org.entando.entando_
  2. _artifactId_ -> _entando-archetype-portal-generic_ 

In the page [How To Use] (https://github.com/entando/entando-archetypes/wiki/How-To-Use), you can find guidelines for installing the ```entando-archetypes```project, and using every Entando archetypes. 