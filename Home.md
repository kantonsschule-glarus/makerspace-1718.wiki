# Makerspace-1718 WIKI #
### Dieses Wiki zur Dokumentation, was haben wir bisher gelernt.

### Ziel vom Makerspace Robotik
Wir entwickeln Roboter, lernen etwas dazu und haben Spass. Wir eignen uns die Grundlagen in Robotik an und setzen sie projektorientiert ein.

Wir lernen neben bei das Thema _Computational Thinking_ kennen, bei welchem die Methoden und Prinzipien der Computer-Wissenschaft angewandt werden.

### Grundbestandteile eines Roboters
Mit dem Scribbler haben wir erste Grundbestandteile der Robotik (Mechanik und Elektrik) kennen gelernt und einen funktionierenden Roboter gebaut aus Karton. Weiter haben wir im Grundbestandteil Elektronik ein [Mikrochip fertig gelötet](https://docs.google.com/document/d/1mVke22s8nTuGnYfihMXAtcwBSusgprdPJA-sr_AQ6IQ/edit?usp=sharing).

Im dritten Makerspace Robotik haben wir den ersten Kontakt mit dem weiteren Grundbestandteil Programmierung erhalten und gesehen, wie eine Programmiersprache ausschaut (Text), wie man die bearbeitet (Entwicklungsumgebung, IDE) und auf einen Mikrocontroller (Arduino) überträgt.

Wir lernen den ersten Grundsatz im _Computational Thinking_ kennen: Divide and Conquer (Teile und Herrsche). Wir teilen ein komplexes Problem auf in kleinere einfache Probleme - lösen diese kleineren Probleme und fügen alle Lösungen wieder zu einer Gesamtlösung zusammen.

### Programmierung. Erster Schritt: Problem verstehen.
Wir lernen programmieren. Bevor wir mit programmieren los legen möchten wir wissen, was das Ziel ist und welche Anforderungen wir haben. Es ist wichtig, dass wir ein gemeinsames Verständnis erhalten, was wir konkret programmieren sollen. Wir lernen den Unterschied kennen: 
* Wir haben die richtige Software entwickelt. 
* Wir haben die Software richtig entwickelt.

Damit wir die richtige Software entwickeln können, benötigen wir die Anforderungen, Qualitätskriterien und Rahmenbedingungen. Wir sehen erste Methodik, wie man diese systematisch erarbeiten kann.

Für unseren ersten Roboter finden wir folgende Anforderungen etc:

**Anforderungen**
* A10 Der mobile Roboter wandert autonom im Makerspace.
* A20 Der mobile Roboter erkennt Hindernisse und kann sie umgehen.

**Qualitätsanforderungen**
* Q10 Der Roboter hat im Betrieb eine maximale Reaktionszeit von t < 50ms.
* Q20 Die Kosten vom Roboter Material sollen SFr. 40.00 nicht übersteigen.
* Q30 Der Roboter darf eine maximale Ausdehnung von 40x40cm nicht übersteigen.

**Rahmenbedingungen**
* R10 Im Unterricht wird die Arduino Programmierumgebung und C++ eingesetzt.
* R20 Der Quell-Code der Software liegt Open-Source zur Verfügung in diesem Repository.

### Programmierung. Problem analysieren und eine Lösung dafür entwickeln.
Anhand unseres Roboters versuchen wir einen ersten systematischen Lösungsentwurf. Wir beginnen mit Noun-and-behavior-Extraction schreiben Nomen und Verhalten auf die Wandtafel. Dabei ziehen wir Linien zwischen Nomen und Verhalten und erkennen, welches Nomen welches Verhalten benötigt. Das Nomen Roboter ist verbunden mit wake-up und go-to-goal, Drive ist verbunden mit forward, backward, rotate und stop.

_Computational Thinking_: Interfaces (Schnittstellen) and Information Hiding (Schnittstelle nach aussen bekannt, Implementierung innen verborgen). Damit die einzelnen kleineren Teile zusammen geführt werden können, werden Schnittstellen benötigt. Wir besprechen Schnittstellen anhand vom Roboter Modell. ZB Schnittstelle zwischen Mensch und Schulzimmer-Türe, 220V Steckdose und Stecker, USB Buchse am Laptop und USB Kabel, Mensch und Robot, Robot und Drive (Drive.h) oder Drive und Motor (I2C, elektrische digitale Impulse wie Morse).

### Programmierung. Roboter als abstraktes Modell.
Der Lösungsentwurf zeigt folgende Hierarchie:

* MeinRoboter. Verantwortung: Roboter Hardware initialisieren und Roboter Logik starten. Kollaborator: Robot.
* * Robot. Verantwortung: Definiert das aktuelle Verhalten. Kollaborator: Drive.
* * * Drive. Verantwortung: Koordiniert die beiden Motoren. Kollaborator: Motor.
* * * * Motor (left): Verantwortung: Regelt den linken physikalischen Motor.
* * * * Motor (right): Verantwortung: Regelt den rechten physikalischen Motor.

Diese Hierarchie beschreibt, was in was enthalten ist. Von unten nach oben beschrieben wäre das:
Die beiden Motoren sind enthalten im Drive. Der Drive ist enthalten im Robot. 

Das Funktionsprinzip vom Roboter ist `check-and-behave`. Beim check werden die Sensor-Daten eingelesen und abgespeichert.
Beim `behave` wird das Verhalten ausgeführt in Abhängigkeit der Sensor-Werte. Wenn z.B. der Roboter mit dem Ultraschall Sensor eine Distanz von 100 misst wird das Behavior `wander-around` aktiviert. Wenn die Distanz unter 30 fällt, wird das Behavior `avoid-obstacle` aktiviert. Wenn die Distanz unter 10 fällt, dann wird Behavior `three-point-turn` aktiviert.


_Computational Thinking_: Abstraction. Modellbildung. Wir nehmen konkrete Dinge und finden abstrakte Begriffe dafür. Wir sehen mögliche und unterschiedliche Abstraktions-Richtungen. Wir finden Überbegriffe oder Gemeinsamkeiten. Beispiel: Nils ist ein Mann, ein Mensch, ein Lebewesen, ..., ein Objekt. Frederic ist ein Mann und ein Schüler. Nina ist eine Frau und eine Schülerin. Frederic und Nina sind Schüler - das haben sie gemeinsam - das wäre ein abstrakterer Begriff für die beiden zusammen mit allen anderen Teilnehmern vom Makerspace Robotik. Wir können einen abstrakten Begriff verwenden, um generischer zu sein. Damit werden wir zwar ungenauer, aber wir erreichen mit einem Begriff mehr Personen. Wir reduzieren die Komplexität.

_Computational Thinking_: Abstraction. Patterns. Wir behandeln kurz diese Methodik um vom Problem zur Lösung zu kommen: 
* Konkretes Problem -> Abstraktes Problem -> Abstrakte Lösung -> Konkrete Lösung. 
* Mathe-Beispiel: Konkretes Problem `y = 1/2*(w + q)^2` -> Abstraktes Problem: Binomische Formel `y=(a + b)^2` -> Abstrakte Lösung: `y = a^2 + 2ab + b` -> Konkrete Lösung: `y = 1/2*(w^2 + 2wq + q)`

### Programmierung. Übungen
Gerne darfst du [dieses Spiel](https://studio.code.org/s/mc/stage/1/puzzle/1) durch spielen als Training. Spiele soweit wie du willst. Jede Stufe wird dich tiefer hinein bringen in die Welt der Programmierung.

Klicke das Einführungsvideo weg und wähle deinen Character. Orientiere dich auf diesem Programmier-Arbeitsbereich. Links sind die Blöcke, die rechts in das Programm eingefügt werden per Drag&Drop. Löse die Aufgabe. Dann geht es weiter.

Für die Ladies ist [dieses Spiel](http://partners.disney.com/hour-of-code/wayfinding-with-code?cds) evtl interessanter...

Oder [Starwars](https://studio.code.org/s/starwarsblocks/stage/1/puzzle/1).

### Programmierung. Roboter als konkretes Modell.
Das abstrakte Modell wird übersetzt in ein konkretes Modell mittels der Programmiersprache C++. Wir verwenden C++, weil wir Rahmenbedingung R10 berücksichtigen.

Kompletter Code ist [hier abgelegt](https://github.com/kantonsschule-glarus/makerspace-1718/tree/master/lone-wanderer).

Gestartet und getrieben wird der Roboter mittels diesem Arduino Code (aus Datei [lone-wanderer.ino](https://github.com/kantonsschule-glarus/makerspace-1718/blob/master/lone-wanderer/lone-wanderer.ino)):

	#include "Robot.h"
	/**
	 * This is the lone wanderer robot. It's
	 * purpose in life is to wander around.
	 * @autor: nils
	 */
	Robot robot;

	void setup() {
	  Serial.begin(9600);
	  
	  robot.wakeUp();
	}


	void loop() {
	  robot.check();
	  robot.behave();

	  delay(25);
	}


Die Schnittstelle zum Roboter wird in C++ in der Header-Datei [Robot.h](https://github.com/kantonsschule-glarus/makerspace-1718/blob/master/lone-wanderer/Robot.h) deklariert: 

	#include "Drive.h"

	#ifndef Robot_h
	#define Robot_h

	/*
	 * This is the interface of the robot
	 */
	class Robot {
	  public:
		Robot();
		void wakeUp();
		/**
		 * Checks the sensors and save sensor-data
		 */
		void check();
		/**
		 * Behave upon sensor data
		 */
		void behave();
		
	  private:
		int awakeIndicatorPin;
		Drive drive;
	};

	#endif



Die Schnittstelle oben wird in der Datei [Robot.cpp](https://github.com/kantonsschule-glarus/makerspace-1718/blob/master/lone-wanderer/Robot.cpp) implementiert: 

	#include "Arduino.h"
	#include "Robot.h"
	#include "Drive.h"

	Robot::Robot()
	: awakeIndicatorPin(13),
	  drive()
	{
	  pinMode(awakeIndicatorPin, OUTPUT);
	}

	void Robot::wakeUp(){ 
	  Serial.println("Robot waking up..."); 
	  digitalWrite(awakeIndicatorPin, HIGH);
	  drive.forward();
	  delay(1000);
	  drive.backward();
	  delay(1000);
	  Serial.println("Robot awake"); 
	}

	void Robot::check(){
	  Serial.println("Robot check sensors and save data");
	}

	void Robot::behave(){
	  Serial.println("Robot read data and behave normal");
	}

Die Schnittstelle zum Drive in der Datei [Drive.h](https://github.com/kantonsschule-glarus/makerspace-1718/blob/master/lone-wanderer/Drive.h):

	#ifndef Drive_h
	#define Drive_h
	/**
	 * The drive coordinates the two motors.
	 * 
	 */
	class Drive {
	  public:
		Drive();
		
		void forward();
		void backward();
		void rotate();
		void stop();
	};

	#endif

Sowie die erste Implementierung davon in der Datei [Drive.cpp](https://github.com/kantonsschule-glarus/makerspace-1718/blob/master/lone-wanderer/Drive.cpp):

	#include "Arduino.h"
	#include "Drive.h"

	Drive::Drive(){}

	void Drive::forward(){
	  Serial.println("forward");
	}

	void Drive::backward(){
	  Serial.println("backward");
	}

	void Drive::rotate(){
	  Serial.println("rotate");
	}

	void Drive::stop(){
	  Serial.println("stop");
	}


#
Hilfreicher Comic zum Start mit Arduino: [Arduino Comic](http://arduinocomic.kreativitaet-trifft-technik.de/ArduinoComic-deutsch-PNG.pdf)
