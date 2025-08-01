# T-Display

Da in der einfachsten Form nur ein kleiner LIPO Akku an das Display angeschlossen wird gibt es keinen klassischen Ein/Aus Knopf. Der eingebaute ESP32 Chip verfügt über einen sogenannten DeppSleep Modus, der das Gerät in einen Zustand versetzt, der extrem wenig Strom braucht (ca. 10µA).

## Ausschalten 

Der Taster mit der Beschriftung GPIO35 muss 7 Sekunden gedrückt werden, dann geht das Device in den DeepSleep. Der Vorgang wird durch eine Anzeige im Display extra angezeigt, so dass man direkt eine Rückmeldung erhält, wenn man das Gerät ausschaltet.

## Einschalten 

Durch drücken des anderen Tasters GPIO0 wird das Gerät aus dem Tiefschlaf geholt und startet seine Programmablauf. Alternativ kann auch der Resetknopf gedrückt werden. Beide Funktionen führen zu einem vollständigen Neustart. 

## Hinweis

Es ist aktuell kein Modus vorgesehen, der das Gerät nach einer Zeit X deaktiviert. Solche Mechanismen können bei einem Auftritt ungewollte Seiteneffekte auslösen. Wird vergessen das Gerät in den Sleep Mode zu versetzten, so schaltet das Gerät beim erreichen einer unteren Betriebsspannung des Akkus ab. Ist ein USB Kabel angeschlossen oder wird das Gerät extern bestromt, so schaltet es nicht ab.