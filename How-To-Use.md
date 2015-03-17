In this page the procedure for installing and using the ```entando-archetypes``` project is described.

* open your terminal 
* create an empty directory for your project

 `mkdir ~/my_new_project`

* move to a directory of your choosing

 `cd ~/my_new_project`
  
* `clone` in the following sequence ```entando-core```, ```entando-components```, ```entando-archetypes```projects:

```bash
git clone https://github.com/entando/entando-core
git clone https://github.com/entando/entando-components
git clone https://github.com/entando/entando-archetypes
```

* Install, in the following sequence, the ```entando-core```, ```entando-components```, ```entando-archetypes``` projects:
 
```bash
cd entando-core
mvn clean install -DskipTests
```

```bash
cd entando-components 
mvn clean install -DskipTests
```

```bash
cd entando-archetypes 
mvn clean install -DskipTests
```

* Create an empty directory and generate a test web application:

```bash
 $ mvn archetype:generate -Dfilter=entando
```

The following options are showed:

```bash
1: remote -> org.entando.entando:entando-archetype-bundle-content (Archetype of Bundle for Content Type)
2: remote -> org.entando.entando:entando-archetype-bundle-misc (Archetype of Bundle for Generic Misc related to Entando old version projects)
3: remote -> org.entando.entando:entando-archetype-bundle-page-generic (Archetype of Bundle for Generic Page related to Entando old version projects)
4: remote -> org.entando.entando:entando-archetype-bundle-showlet-generic (Archetype of Bundle for Generic Showlet related to Entando old version projects)
5: remote -> org.entando.entando:entando-archetype-bundle-theme-generic (Archetype of Bundle for Theme)
6: remote -> org.entando.entando:entando-archetype-bundle-widget-generic (Archetype of Bundle for Widget)
7: remote -> org.entando.entando:entando-archetype-plugin-generic (Archetype of Widget)
8: remote -> org.entando.entando:entando-archetype-portal-bootstrap (Archetype of Entando Portal based on Twitter Bootstrap)
9: remote -> org.entando.entando:entando-archetype-portal-generic (Archetype of generic Entando Portal)
```

* Now choose the archetype