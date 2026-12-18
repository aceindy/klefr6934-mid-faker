This is the yaml for an ESP32 in combination with a TTL2RS485 in order to 'fake' a KLEFR6934/PRO380 MID energy meter connected to a Technivolt 100 / 101 EV charger using the energy data from Home Assistant.

The StandAlone version is just using the energy data from home-assistant 1:1 without any manilpulation.

The Technivolt101 version is manipulating the energy data to take solar-production and energy prices into consideration.

<img width="1627" height="354" alt="image" src="https://github.com/user-attachments/assets/01d95ec6-6de0-4176-b473-daab01ce6a26" />

PS: Based on https://github.com/keerekeerweere/ESPhome-simulate-eastron-SDM630-DSMR , big thanks!
<img width="551" height="326" alt="image" src="https://github.com/user-attachments/assets/3ac372cf-9be3-4ac6-908f-9f869e21c403" />
# Wiring:
#   ESP32 GPIO16 (RX)  ->  RXD (XY-485 module)
#   ESP32 GPIO17 (TX)  ->  TXD (XY-485 module)
#   ESP32 3.3V         ->  VCC (XY-485 module)
#   ESP32 GND          ->  GND (XY-485 module)
#   XY-485  A+         ->  CN20 pin 6 (Technivolt)
#   XY-485  B-         ->  CN20 pin 5 (Technivolt)
#   +5V  power         ->  CN20 pin 8 (Technivolt)
#   GND  ground        ->  CN20 pin 7 (Technivolt)
