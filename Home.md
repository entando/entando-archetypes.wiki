An archetype is a Maven project templating toolkit offering original pattern/model from which all other things of the same kind are made. In this perspective, ```entando-archetypes``` provides patterns to kickstart your basic Entando web application development and components.

```entando-archetypes``` provides the archetypes of:
* _Bundle_ for _Content Type_, _Theme_, _Widget_, _Plugin_
* _Generic web application_
*_Web Application based on Bootstrap
* _Entando sample based on Inspinia toolkit_

A Maven project is characterized by:
* _a groupId_ is generally unique amongst an organization or a project
* _artifactId_ is generally the name that the project is known by
* _version_ is the version of the project

Maven will ask these to you in three steps. Finally, Maven will ask you the package structure for your code.

 ```entando-archetypes``` includes the following modules, having _a groupId_ -> _org.entando.entando_ and _version_ -> latest project's version:

1. **bundle-content-type** provides the archetype of content type's bundle. It is characterized by:
 * _artifactId_ -> _entando-archetype-bundle-content_ 
   
2. **bundle-theme** provides the archetype of theme's bundle. It is characterized by:
  * _artifactId_ -> _entando-archetype-bundle-theme-generic_   

3. **bundle-widget** provides the archetype of widget's bundle. It is characterized by:
  * _artifactId_ -> _entando-archetype-bundle-widget-generic_  

4. **plugin** provides the archetype for plugin. It is characterized by:
  * _artifactId_ -> _entando-archetype-plugin-generic_ 

5. **entando-sample** provides the archetype for basic Entando web application based on Bootstrap. It is characterized by:
  * _artifactId_ -> _entando-archetype-portal-bootstrap_ 

6. **portal-generic** provides the archetype for generic Entando web application. It is characterized by:
  * _artifactId_ -> _entando-archetype-portal-generic_ 
7. **webapp-app-bpm** is the Maven archetype to build a generic web application based on Inspinia toolkit. It is 
   characterized by: 
 * _artifactId_ -> _entando-sample_ 

In the page [How To Use The Archetypes](https://github.com/entando/entando-archetypes/wiki/How-To-Use-The-Archetypes), you can find guidelines for installing the ```entando-archetypes```project.
