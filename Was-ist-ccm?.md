Hier gibt es in aller Kürze die Antworten auf die grundlegensten Fragen.

### Was bedeutet _ccm_? ###
_ccm_ steht für **c**lientside **c**omponent **m**odel, übersetzt also clientseitiges Komponentenmodell.

### Woher stammt _ccm_? ###
Die Konzeption und Umsetzung des Komponentenmodells erfolgte erstmals im Jahr 2015 in der Master-Thesis "Eingebettetes kollaboratives E-Learning" von André Kless an der Hochschule Bonn-Rhein-Sieg im Studiengang "Master Informatik". Seitdem wird _ccm_ von ihm als wissenschaftlicher Mitarbeiter im Rahmen des Forschungsprojektes "Work&Study" an der Hochschule kontinuierlich weiterentwickelt.

### Was bringt _ccm_? ###
_ccm_ ermöglicht es in beliebige Webseiten per JavaScript _ccm_-Komponenten _on-demand_ und _cross-domain_ einzubetten. On-demand bedeutet, dass Komponenten nicht nur beim Neuladen einer Webseite, sondern jederzeit auch im Nachhinein noch asynchron eingebunden werden können. Cross-domain bedeutet, dass Komponenten auch von Servern anderer Domänen einbindbar sind.

### Was bringt so eine _ccm_-Komponente?
Die als _ccm_-Komponente umsetzbaren Möglichkeiten reichen von einfachen statischen Inhalten über komplexe interaktive Webanwendungen bis hin zu mobilen Web-Apps mit Offlinefunktionalität und Echtzeitkommunikation. Die Echtzeitkommunikation ist dabei nicht nur zwischen Clients auf der gleichen Webseite möglich, sondern auch cross-domain mit Clients anderer Webseiten, bei denen _ccm_ ebenfalls eingebunden ist. Kurz gesagt: Alles mit HTML, CSS und JavaScript umsetzbare ist auch als ccm-Komponente umsetzbar und alles was in Form einer _ccm_-Komponente umgesetzt wird, kann in jeder Webseite (auch mehrfach) eingebettet werden. Eine Komponente bekommt bei ihrer Verwendung einen Bereich der Webseite zugewiesen (default ist body-Tag), dessen Inhalt dann von ihr gestaltet wird. 

### Unterschied zu iFrames?
Das Layout und das Design der eingebetten Inhalte läßt sich, anders als bei iFrames (`<iframe>`-Tags), vom Webseitenentwickler nachträglich mittels CSS und responsivem Webdesign verändern, um trotz Einbindung externer Inhalte ein konsistentes Layout der Webseite zu erzielen. 

### Welche Voraussetzungen? ###
Um _ccm_ zu verwenden, wird lediglich Internetzugang und ein moderner Webbrowser in einer aktuellen Version benötigt.
