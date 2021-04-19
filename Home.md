# Robotik Projekt SoSe21 Teilgebiet 1

## Hardware
* Clearpath Husky UGV (https://clearpathrobotics.com/husky-unmanned-ground-vehicle-robot/)
* Sterolabs ZED2 Sterocamera (https://www.stereolabs.com/zed-2/)
* XXX Laserscanner (TBD)
* XXX GPS Modul (TBD)
* X86 Rechner als Interface zum UGV
* Nvidia Xavier NX zur Sensordatenverwaltung und für Berechnungen

## Software
### x86 Rechner
* Ubuntu 20.04 LTS
* ROS1 Noetic (über apt)
* Husky ROS Suite (https://github.com/husky/husky)
### Xavier NX
* Jetpack 4.5.1 (Basierend auf Ubuntu 18 LTS)
* CUDA 10.2
* CUDNN 8.0
* TensorRT 7.1.3.0
* ZED SDK 4.5 for Jetson
* ROS1 Noetic (Build from Source) Setup File unter ~/ws_/ros1_catkin/devel/setup.bash
* ROS2 Foxy (Build from Source) Setup File unter ~/ws_/ros2_colcon/install/setup.bash

## Starten
1. Anstecken des Brückenschalter des UGV
2. Deaktivieren vom E-Stop und Anschalten des Rechner   
**Ab hier kann der UGV durch den Controller gesteuert werden und Infotopics werden gepublished!!!!**
3. Betätigen des Batterietrennschalter um Laserscanner und Xavier NX zu starten
4. Starten der benötigten Software auf dem Xavier NX

## Zugriff
Der UGV stellt sobald er gestartet wurde, das 2.4GHz WiFi Netz `RobotikProjektAlex` bereit, über welches ihr Zugriff auf alle benötigten Geräte bekommt. Die Rechneneinheiten sind über ssh auf Port 22 erreichbar. Der Benutzername ist jeweils `alex`, das Passwort ist überall das gleiche und wird euch vom Projektverantwortlichem mitgeteilt. Im Normalfall sollte Zugriff auf den x86 Rechner nicht nötig sein, außer an den Treibern des UGV sollen Dinge verändert werden.
* Xavier NX 192.168.X.X
* x86 192.168.X.X
* Laserscanner 192.168.X.X

## Stromversorgung
Das System besteht aus zwei mehr oder weniger unabhängigen Kreisen, dem UGV und der Sensorverarbeitung, beide Teile werden von einzelnen Akkumulatoren mit Strom versorgt, welche man vor jeder Fahrt überprüfen sollte.  
Eine kurze Anleitung zum Laden beider Akkus folgt in Kürze.

## Anmerkungen
Da es für den Xavier NX keine Pakete für die genutzen ROS Versionen gibt, müssen zusätzlich benötigte Pakete in einem eigenen Workspace hinzugefügt werden, damit diese funktionieren.

## Weiterführende Links
* http://wiki.ros.org/Robots/Husky
* https://www.stereolabs.com/docs/integrations/


## Backup
Für den Fall der Fälle, steht ein Backup des Systems in grundlegender Konfiguration zur Verfügung, welches wieder aufgespielt werden kann. Dies benötigt aber einiges an Zeit und sollte nicht zur Gewohnheit werden.

## Befahrbare Wege

[[preview]](./imgs/BefahrbareWege1.png)

In Absprache mit der TU Bergakademie Freiberg und der Stadt Freiberg, kann der Roboter auf den Gehwegen der Straße/Wege betrieben werden, die in der Karte mit grün markiert sind.
An Straßen, die mit rot markiert sind, darf der Roboter lediglich transportiert werden.
Auf allen weiteren Wegen/Straßen sollte der Roboter weder transportiert noch betrieben werden!
