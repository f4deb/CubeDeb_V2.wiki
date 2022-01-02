# 1  Description de la carte Power Cube V2-00

## 1.1 Présentation
Carte de gestion des alimentations. 
La tension d'entrée peut varier de 6V à 24V.
Elle fournira les tensions permettant le bon fonctionnement des cartes connectées au BUS du Cube.

## 1.2  Cahier des charges
Cette carte doit :
- fournir une tension de 12V
- fournir une tension de 5V pour l'analogique
- fournir une tension de 5V pour le numérique
- fournir une tension de 3V3 pour le numérique
- mesurer le courant consommer sur le 12V
# 2  Schéma fonctionnel


# 3  Schéma Structurel

![](https://github.com/f4deb/wiki-img/blob/master/cube/powercube/V1-00/Power_Board-2021V1C.png)
![](https://github.com/f4deb/wiki-img/blob/master/cube/powercube/V1-00/Power_Board-2021V1B.png)
![](https://github.com/f4deb/wiki-img/blob/master/cube/powercube/V1-00/Power_Board-2021V1A.png)

# 4  PCB

![](https://github.com/f4deb/wiki-img/blob/master/cube/powercube/V1-00/B.CU.png)
![](https://github.com/f4deb/wiki-img/blob/master/cube/powercube/V1-00/F.CU.png)
![](https://github.com/f4deb/wiki-img/blob/master/cube/powercube/V1-00/TOP-SILK.png)
![](https://github.com/f4deb/wiki-img/blob/master/cube/powercube/V1-00/BOTTOM-SILK.png)


# 5  Vues 3D

![](https://github.com/f4deb/wiki-img/blob/master/cube/powercube/V1-00/3D1.png)
![](https://github.com/f4deb/wiki-img/blob/master/cube/powercube/V1-00/3D2.png)
![](https://github.com/f4deb/wiki-img/blob/master/cube/powercube/V1-00/3D1.png)

# 6  Nomenclature

LABEL | Valeur | Empreinte |
---------------------- | ------------- | ------------- |
C1	| C	| Capacitor_SMD:C_0603_1608Metric | 
C2001 |	47n |	Capacitor_SMD:C_0603_1608Metric|
C2002, C2012 |	10µ/35V |	Capacitor_Tantalum_SMD:CP_EIA-7343-31_Kemet-D|
C2003, C2013, C2022, C2024, C2034 |	47n |	Capacitor_SMD:C_0603_1608Metric_Pad1.08x0.95mm_HandSolder|
C2004, C2014, C2025, C2035 |	220p |	Capacitor_SMD:C_0603_1608Metric_Pad1.08x0.95mm_HandSolder|
C2005, C2015, C2026, C2036 |	22n |	Capacitor_SMD:C_0603_1608Metric_Pad1.08x0.95mm_HandSolder|
C2006, C2016, C2027, C2037 |	CP |	Capacitor_Tantalum_SMD:CP_EIA-7343-31_Kemet-D|
C2007, C2008, C2017, C2018, C2028, C2029, C2038, C2039 |	100µ |	Capacitor_Tantalum_SMD:CP_EIA-7343-31_Kemet-D|
C2010, C2011, C2020, C2021, C2031, C2032, C2041, C2042 |	100n |	Capacitor_SMD:C_0603_1608Metric_Pad1.08x0.95mm_HandSolder|
C2023, C2033 |	10µ/25V |	Capacitor_Tantalum_SMD:CP_EIA-7343-31_Kemet-D|
C? |	CP | |	
D1 |	D_Zener |	Diode_SMD:D_0805_2012Metric|
D2001, D2003-D2006, D2008-D2010 |	MBRS130LT3G |	Diode_SMD:D_SMB|
D2002 |	SMAJ36A |	Diode_SMD:D_SMA|
D2011-D2015 |	LED_Dual_CCA |	LED_SMD:LED_LiteOn_LTST-S326|
e1 |	SolderJumper_2_Open |	Jumper:SolderJumper-2_P1.3mm_Open_TrianglePad1.0x1.5mm|
J1 |	Conn_01x02_Male |	Connector_Phoenix_MSTB:PhoenixContact_MSTBA_2,5_2-G-5,08_1x02_P5.08mm_Horizontal|
J1001, J1002 |	Conn_02x20_Odd_Even |	Connector_PinSocket_2.54mm:PinSocket_2x20_P2.54mm_Vertical|
JP1-JP3 |	SolderJumper_2_Open |	Jumper:SolderJumper-2_P1.3mm_Open_TrianglePad1.0x1.5mm|
L2001, L2004 |	10µH/4.7A |	Inductor_SMD:L_Bourns-SRR1005|
L2002, L2003, L2005, L2006 |	22µH/3.3A |	Inductor_SMD:L_Bourns-SRR1005|
Q2001-Q2004 |	IRLL3303 |	Package_TO_SOT_SMD:SOT-223-3_TabPin2|
Q?, Q? |	BC847 |	Package_TO_SOT_SMD:SOT-23|
R1, R4-R9, R12, R17, R18, R? |	10k |	Resistor_SMD:R_0603_1608Metric|
R2 |	100 |	Resistor_SMD:R_0603_1608Metric|
R3, R10 |	1k |	Resistor_SMD:R_0603_1608Metric|
R11, R? |	100k |	Resistor_SMD:R_0603_1608Metric|
R13, R15 |	47k |	Resistor_SMD:R_0603_1608Metric|
R14, R16 |	R |	Resistor_SMD:R_0603_1608Metric|
R2001 |	5k6 |	Resistor_SMD:R_0603_1608Metric_Pad0.98x0.95mm_HandSolder|
R2002 |	0 |	Resistor_SMD:R_0603_1608Metric_Pad0.98x0.95mm_HandSolder|
R2003, R2007, R2011 |	3k3 |	Resistor_SMD:R_0603_1608Metric_Pad0.98x0.95mm_HandSolder|
R2004, R2008, R2012, R2016 |	4k7 |	Resistor_SMD:R_0603_1608Metric_Pad0.98x0.95mm_HandSolder|
R2005, R2009 |	10k |	Resistor_SMD:R_0603_1608Metric_Pad0.98x0.95mm_HandSolder|
R2013 |	22k |	Resistor_SMD:R_0603_1608Metric_Pad0.98x0.95mm_HandSolder|
R2014 |	1.5k |	Resistor_SMD:R_0603_1608Metric_Pad0.98x0.95mm_HandSolder|
R2015 |	2k7 |	Resistor_SMD:R_0603_1608Metric_Pad0.98x0.95mm_HandSolder|
R2017, R2018 |	3.3k |	Resistor_SMD:R_0603_1608Metric_Pad0.98x0.95mm_HandSolder|
R2006, R2010, R2019, R2020 |	1k |	Resistor_SMD:R_0603_1608Metric_Pad0.98x0.95mm_HandSolder|
R2021 |	470 |	Resistor_SMD:R_0603_1608Metric_Pad0.98x0.95mm_HandSolder|
R? |	1k	| |
R?, R?, R? |	R |	
RV? |	R_POT	| |
SW1 |	SW_SPST |	F4DEB-LIBRARY-KICAD5:BOUTON_SWITCH_CMS|
U1 |	BTS50055-1TMA |	Package_TO_SOT_SMD:TO-263-7_TabPin4|
U2 |	MCP3427-xUN |	Package_SO:MSOP-10_3x3mm_P0.5mm|
U3 |	MCP3428 |	Package_SO:SSOP-14_5.3x6.2mm_P0.65mm|
U2001-U2004 |	L5973D |	Package_SO:SOIC-8-1EP_3.9x4.9mm_P1.27mm_EP2.95x4.9mm_Mask2.71x3.4mm_ThermalVias
U? |	MC33172	| |

# 7  Validation de la carte

# 8  Change Logs :

V2-00 : Version de base

->V2-00 
           

#9 PHOTOS