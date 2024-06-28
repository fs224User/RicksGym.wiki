<p style="text-align: center;  font-weight: 1000; font-size: 3rem">Pflichtenheft - Personalverwaltung</p>


<p style="margin: auto; text-align: center; font-weight: 1000; font-size: 2rem">Team: Leon, Allan, Tim</p>

<div style="page-break-after: always;"></div>

# Inhaltsverzeichnis

#### 1. Ausgangssituation
#### 2. Aufgabenstellung
#### 3. Implementierungsentwurf
>##### 3.1 System aus Nutzerperspektive
>##### 3.2 GUI - Mockup
>##### 3.3 Aktivitätsdiagramm

#### 4. Umsetzung der Funktionalitäten
>##### 4.1 Klassendiagramm
>##### 4.2 Datenbank

#### 5. Zeitplanung

---

<div style="page-break-after: always;"></div>

## 1. Ausgangssituation
Im Rahmen der Implementierung für die Fittnessstudio-Software fiel auf das eine Personalverwaltung benötigt wird.
Diese soll alle nötigen Funktionen für eine Verwaltung von Mitarbeitern zur Verfügung stellen.
Außerdem soll sich sowohl das Backend als auch die GUI am Ende des gesamten Projektes natlos mit den anderen Teil-Apps sowie dem gesamten System verknüpfen und integrieren lassen.

---

## 2. Aufgabenstellung
Um die Personalverwaltung zu vereinfachen, fordert die 
    
    1. Mitarbeiter hinzufügen
    2. Mitarbeiter löschen
    3. Übersicht aller Mitarbeiter anzeigen 
    4. Tracken von: 
        => Name, Alter, Position, Gehalt, Bankdaten 
           und Eintrittsdatum (Jahre in Anstellung)
    5. Exportieren und Importieren der gesamten Angestelltenliste nach/ von CSV
    6. Filtern der Liste nach Parametern
    7. Spezifische Mitarbeiter Suchen 

Der Techstack setzt sich aus den folgenden Technologien zusammen:

    1. Techniken => OOP, MVC, Polymorphie (Interfaces)
    2. GUI => C# WPF
    3. Backend => C#, OracleDB

---

<div style="page-break-after: always;"></div>

## 3. Implementierungsentwurf

#### 3.1 System aus Nutzerperspektive

![UseCase](https://github.com/fs224User/RicksGym/blob/Personalverwaltung-Wiki-Assets/Wiki-Assets-Personalverwaltung/UseCase.PNG)

---

#### 3.2 GUI - Mockup
![Mockup](https://github.com/fs224User/RicksGym/blob/Personalverwaltung-Wiki-Assets/Wiki-Assets-Personalverwaltung/Mockup.png)

---

### 3.3 Aktivitätsdiagramm
![ActivityDiagram](https://github.com/fs224User/RicksGym/blob/Personalverwaltung-Wiki-Assets/Wiki-Assets-Personalverwaltung/Aktivit%C3%A4tsdiagramm.PNG)

---

<div style="page-break-after: always;"></div>

## 4. Umsetzung der Funktionalitäten
#### 4.1 Klassendiagramm

![Klassendiagramm](https://github.com/fs224User/RicksGym/blob/Personalverwaltung-Wiki-Assets/Wiki-Assets-Personalverwaltung/Klassendiagramm.PNG)

---

##### 4.2 Datenbank
    Um die benötigten Daten zu speichern und zu verwalten,
    wird eine Oracle-Datenbank benutzt.
    Für die Personalverwaltung wird die Tabelle wie folgt definiert:

|ID|FirstName|LastName|Email|Telephone|JobTitle|Salary|IBAN|Gender|Address|Birthdate|StartDate|
 |---|---|---|---|---|---|---|---|---|---|---|---| 

---

## 5. Zeitplanung
|Aufgabe|Zeit in Stunden|Teammitglied|
|-------|---------------|------------|
|DatabaseHandler|8|Tim|
|FileHelper|2|Tim|
|Employee|6-8|Allan|
|GUI|12|Leon|