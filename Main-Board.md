# 1  Description de la carte Main Board V2-00

## 1.1 Présentation

## 1.2  Cahier des charges
Cette carte doit :
- Connecteur ICD3 RJ12
- Connecteur USB
- Connecteur GH4 JST => UART0-5V
- Deux leds bicolores
- Contrôle des tensions d'alim sur entrées analogiques
- Horloge 32.768Khz Timer1
- Reférence de tension de 2.048V fournit par un MCP1501 de chez Microchip
- I2C1 => EEPROM 24LC1025 Adresse : 0
- I2C1 => Capteur de Température LM75A Adresse : 0
- I2C1 => Horloge Temps Réel PCF8563T 
- I2C1 => Contrôleur afficheur 4x 7 Segments 
- 4 Afficheurs 7 segments 0.28"


# 2  Schéma fonctionnel
![](https://github.com/f4deb/draw-io/blob/master/CubElec-CPUV2-00.drawio.png)

# 3  Schéma Structurel
![](https://github.com/f4deb/wiki-img/blob/master/cube/MAIN/V2-00/MAIN-SCH1.png)
![](https://github.com/f4deb/wiki-img/blob/master/cube/MAIN/V2-00/MAIN-SCH2.png)
![](https://github.com/f4deb/wiki-img/blob/master/cube/MAIN/V2-00/MAIN-SCH3.png)
# 4  PCB
![](https://github.com/f4deb/wiki-img/blob/master/cube/MAIN/V2-00/PCB1.png)
![](https://github.com/f4deb/wiki-img/blob/master/cube/MAIN/V2-00/PCB2.png)
![](https://github.com/f4deb/wiki-img/blob/master/cube/MAIN/V2-00/PCB3.png)
![](https://github.com/f4deb/wiki-img/blob/master/cube/MAIN/V2-00/PCB4.png)
# 5  Vues 3D
![](https://github.com/f4deb/wiki-img/blob/master/cube/MAIN/V2-00/3D1.png)
![](https://github.com/f4deb/wiki-img/blob/master/cube/MAIN/V2-00/3D2.png)
![](https://github.com/f4deb/wiki-img/blob/master/cube/MAIN/V2-00/3D3.png)
# 6  Nomenclature

LABEL | Valeur | Empreinte |
---------------------- | ------------- | ------------- |
C1|	C|	Capacitor_SMD:C_0603_1608Metric|

# 7  Validation de la carte

# 8  Change Logs :

V2-00 : Version de Base     
V2-10 : Ajout condensateur 10F/2.7V en série avec C204      
        C3012 : 100nF -> 2.2µF
        Ajout condensateur 300pF sur OUT de U2002
        Modification empreinte quartz 24Mhz


# 9 PHOTOS