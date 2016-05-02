Hier gibt es in aller Kürze die Antworten auf die grundlegensten Fragen.

### Was bedeutet _ccm_? ###
_ccm_ steht für **c**lientside **c**omponent **m**odel, übersetzt also clientseitiges Komponentenmodell.

### Woher stammt _ccm_? ###
Die Konzeption und Umsetzung des Komponentenmodells erfolgte erstmals im Jahr 2015 in der Master-Thesis "Eingebettetes kollaboratives E-Learning" von André Kless an der Hochschule Bonn-Rhein-Sieg im Studiengang "Master Informatik". Seitdem wird _ccm_ von ihm als wissenschaftlicher Mitarbeiter im Rahmen des Forschungsprojektes "Work&Study" an der Hochschule kontinuierlich weiterentwickelt.

### Was bringt _ccm_? ###
_ccm_ ermöglicht es in beliebige Webseiten per JavaScript _ccm_-Komponenten _on-demand_ und _cross-domain_ einzubetten. On-demand bedeutet, dass Komponenten nicht nur beim Neuladen einer Webseite, sondern jederzeit im Nachhinein noch asynchron eingebunden werden können. Cross-domain bedeutet, dass Komponenten auch von Servern anderer Domänen einbindbar sind.

### Was bringt eine _ccm_-Komponente?
Die als _ccm_-Komponente umsetzbaren Möglichkeiten reichen von einfachen statischen Inhalten über komplexe interaktive Webanwendungen bis hin zu mobilen Web-Apps mit Offlinefunktionalität und Echtzeitkommunikation. Die Echtzeitkommunikation ist dabei nicht nur zwischen Clients auf der gleichen Webseite möglich, sondern auch cross-domain mit Clients anderer Webseiten, bei denen _ccm_ ebenfalls eingebunden ist. Kurz gesagt: Alles mit HTML, CSS und JavaScript umsetzbare ist auch als _ccm_-Komponente umsetzbar und alles was in Form einer _ccm_-Komponente umgesetzt wird, kann in jeder Webseite (auch mehrfach) eingebettet werden.

### Unterschied zu iFrames?
Layout und Design der eingebetten Inhalte können von der Webseite, anders als bei iFrames (`<iframe>`-Tags), selbst festgelegt oder angepasst werden. Dadurch kann trotz der Einbindung externer Inhalte ein konsistentes Layout der Webseite erzielt werden und die durch die Komponente eingebetteten Inhalte sind an ein bestehendes (insbesondere auch responsives) Corporate Design anpassbar. Zudem kennt eine Komponente zur Laufzeit die Höhe und Breite ihres Webseitenbereichs und kann ihre Inhalte so dem verfügbaren Platz dynamisch anpassen.

### Weitere Vorteile? ###

**Modularität**:
Der komponentenorientierte Ansatz erlaubt es Komponenten andere Komponenten wiederzuverwenden, also deren Komposition. Dadurch implementiert eine Komponente selbst immer nur das, was nicht durch Komposition bereits abgedeckt werden kann. Eine einzelne lose gekoppelte Komponente verfügt dadurch über eine sehr geringe Komplexität, die von einem einzelnen Entwickler ideal bewältigt werden kann. Bei einer Komponente handelt es sich stets um eine einzelne kleine JavaScript-Datei (unter 100KB, weniger als 1000 Zeilen).

**Datenhaltung**:
Über den _ccm_-Service für die Datenhaltung können Datensätze auf einer von drei Ebenen verwaltet werden. Auf der ersten Ebene handelt es sich um flüchtige Daten, die nach dem Neuladen der Webseite wieder verloren gehen. Auf der zweiten Ebene bleiben die Daten auch nach dem Neuladen der Webseite erhalten. Auf der dritten Ebene werden die Daten serverseitig gespeichert, wobei alternativ statt HTTP auch das WebSocket-Protokoll für Echtzeitkommunikation genutzt werden kann. Ein Komponentenentwickler kann jederzeit auf eine andere Datenebene umschalten und arbeitet zu deren Verwendung einheitlich mit einer sehr schlanken Schnittstelle die lediglich aus den Methoden `get`, `set` und `del` besteht.

**Einbettbarkeit**:
Bei der Einbettbarkeit ist auch die Mischung aus on-demand und cross-domain noch einmal hervorzuheben. Ein Internetnutzer kann sich auf einer beliebigen Webseite befinden und dort jederzeit _ccm_-Komponenten nachträglich integrieren. Um an benötigte Inhalte zu gelangen, muss somit nicht mehr eine bestimmte Webseite oder Plattform betreten werden.

### Welche Voraussetzungen? ###
Um _ccm_ zu verwenden, wird lediglich ein moderner Webbrowser in einer aktuellen Version mit Internetzugang und aktiviertem JavaScript benötigt.

### Welche Lizenzbedingungen? ###
Komponenten können generell von deren Entwicklern unter beliebige Lizenzen gestellt werden. Die _ccm_-Laufzeitumgebung (`ccm.js`, ~20KB) darf nicht verändert, aber frei verwendet werden. Sie steht unter einer leicht abgewandelten MIT-Lizenz, die lediglich deren Modifikation untersagt, um für einheitliche Schnittstellen zu sorgen.

***

[← Zurück zur Startseite](Home) | (Tutorial-1%3A-"Hello, World!"%3F) [Weiter zu Tutorial 1: "Hello, World!" →](Tutorial-1%3A-"Hello, World!"%3F)