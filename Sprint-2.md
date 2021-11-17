Program-specifikation
 
Der ønskes et bygningsadministrationssystem, hvori bygninger og deres associerede sensorer og aktuatorer kan administreres.Bygninger der skal repræsenteres i systemet indeholder sensorer og aktuatorer. 
Hver bygning kan være associeret med flere sensorer og/eller aktuatorer.Det skal i systemet være muligt at se en oversigt over bygninger og det skal være muligt at se de sensorer og aktuatorer der er associeret med hver bygning i systemet.
Der findes overordnet set to typer af sensorer: En temperatursensor, hvorfra der kan læses en temperatur for en given bygning (eller for et givent sted i denne bygning), og en CO2 sensor der kan måle CO2 niveauet for bygningen (eller for et givent sted i denne bygning).
Det skal være muligt at tilføje og fjerne sensorer og aktuatorer fra en bygning, ligesom det skal være muligt at tilføje eller fjerne bygninger fra systemet.
 
Workshop – Kravspecifikation - ufuldstændig
Krav ID
Navn
Beskrivelse
F01
Tilføjelse af bygning
Det skal være muligt at tilføje en bygning til systemet. En bygning er kendetegnet ved et unikt navn,
F02
Fjernelse af bygning
Det skal være muligt at fjerne en bygning fra systemet, hvorved sensorer og aktuatorer associeret med bygningen også fjernes.
F03
Tilføjelse af sensor
Det skal være muligt at tilføje en sensor til systemet og associere denne med en bygning. En sensor er kendetegnet ved et unikt navn, en type (CO2/Temperatur) og dens nuværende værdi. Værdien er indtil videre bare en dummyværdi, da der i dette system ikke skal interfaces mod hardware.
F04
Fjernelse af sensor
Det skal være muligt at fjerne en given sensor fra systemet, hvorved den fjernes fra den bygning som den er associeret med.
F05
Tilføjelse af aktuator
Det skal være muligt at tilføje en aktuator til systemet og associere denne med en bygning. En aktuator er kendetegnet ved et unikt navn, en type (kun ventilation indtil videre), og dens nuværende setpunkt.
F06
Ændring af aktuatorværdi
Det skal være muligt at ændre setpunkts-værdien for en aktuator.
F07
Hent aktuatorværdi
Det skal være muligt at udlæse setpunktsværdien for en given aktuator.
F07
Liste over bygninger
Det skal være muligt at hente en liste over bygninger der er tilføjet til systemet.
F08
Liste over aktuatorer
Det skal være muligt at hente en liste over aktuatorer associeret med en given bygning.
F09
Fjernelse af aktuator
Det skal være muligt at fjerne en given aktuator fra systemet, hvorved den fjernes fra den bygning som den er associeret med.
F10
List af sensorer og deres typer
Det ska l være muligt at hente en liste over sensorer associeret med en given bygning samt deres type.
F11
Hent sensorværdi
Det skal være muligt at  læse temperaturen i en given bygning eller for et givent sted.

 
Klassekandidater
Metodekandidater
Bygningsadministrationssystem
Administrere
Bygninger
Repræsentere
Sensorer
Se oversigt over bygninger
Aktuatorer
Associere sensorer og/eller aktuatorer
Temperatur sensorer
Se sensorer og aktuatorer
CO2 sensorer
Måle CO2
 
Tilføje og fjerne sensorer/aktuatorer
 
Måle temperatur
 
Måle et givent sted i en given bygning
 
Tilføje og fjerne bygninger

 CRC Kort
Administrationssystem
Responsibilities
Collaborators
Kan tilføje en sensor
Kan tilføje en aktuator
kan tilføje en bygning
kan fjerne sensor
kan fjerne aktuator
kan fjerne bygning
Kan vise liste over bygninger
kan vise liste over sensorer
kan vise liste over aktuatorer
Kan hente temperaturværdi over en given bygning eller sted
kan 
Kan hente aktuatorværdi over en given bygning
sensor
aktuator
bygning



Bygninger	
Responsibilities
Collaborators
Skal kunne associeres med sensorer
Skal kunne associeres med aktuatorer



Sensorer
Aktuatorer






Sensorer
Responsibilities
Collaborators
Skal have en oversigt over alle sensorer
Skal have en oversigt over alle temperaturer
Skal have en oversigt over alle CO2 tal
Administrationssystem
Temperatur sensor
CO2 sensor



Aktuatorer
Responsibilities
Collaborators
Skal kunne have en tænd og sluk egenskab




Temperatur sensorer
Reponsibilities
Collaborators
Skal kunne måle temperatur
Skal kunne lave en liste og sende den til liste af sensorer
Sensorer

CO2 sensorer
Reponsibilities
Collaborators
Skal kunne måle CO2 niveauet
Skal kunne lave en liste og sende den til liste af sensorer
Sensorer

![](https://raw.githubusercontent.com/wiki/ElskerHappyFeet/Workshop1.2/UML.png)
