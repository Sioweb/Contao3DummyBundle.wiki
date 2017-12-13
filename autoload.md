# Autoload

Contao benötigt eine Reihe von Vorgaben, um alle Dateien des neuen Modules zu finden und ggf. um euer Modul erst nach bestimmten Modulen zu laden. 

## Autoload.ini

Wollt ihr das Modul `News` erweitern, macht es Sinn, euer Modul erst nach `News`zu laden. Dazu dient die Datei `/config/autoload.ini` 

```
requires[] = "core"  
requires[] = "news"
```

## Autoload.php

In autolaod.php definiert ihr welche Namespaces euer Modul nutzt, wo welche Klassen zu finden sind und wo Contao nach euren Templates suchen soll. 

### Namespace

Namespaces sind in Contao 3.x keine Pflicht. Sie dienen lediglich dazu, die Core-Klassen leichter überschreiben zu können. Es steht aber jedem frei, trotzdem einen Namespace zu definieren, der zu seinen Projekten außerhalb von Contao passt. 


```
// Firma\
// Firma\Contao\
// Firma\CMS\extension\name
ClassLoader::addNamespaces(array(
  'sioweb\contao\extensions\dummy'
));
```

### Classloader

Der Contao 3.x Classloader ist nicht sonderlich performant aber leicht zu bedienen. Jede Klasse wird hier als Array-Index mit Namespace angegeben und mit Pfad zur Datei selbst als `value`.

```
ClassLoader::addClasses(array(
  // classes
  'sioweb\contao\extensions\dummy\BackendDummy'   => 'system/modules/dummy/classes/BackendDummy.php',
  // models
  'sioweb\contao\extensions\dummy\DummyModel'     => 'system/modules/dummy/models/DummyModel.php',
  // modules
  'sioweb\contao\extensions\dummy\ModuleDummy'    => 'system/modules/dummy/modules/ModuleDummy.php',
  // elements
  'sioweb\contao\extensions\dummy\ContentDummy'   => 'system/modules/dummy/elements/ContentDummy.php',
));

```

### Templates

Alle Templates die in eurem Modul verwendet werden, müssen entsprechend dem folgendem Beispiel registriert werden. Es ist empfehlenswert, die Templates in Unterverzeichnissen zu sortieren.

```
TemplateLoader::addFiles(array(
 'mod_dummy'   => 'system/modules/dummy/templates',
 'be_dummy'    => 'system/modules/dummy/templates/be',
));
```