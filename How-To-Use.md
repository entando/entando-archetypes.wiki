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