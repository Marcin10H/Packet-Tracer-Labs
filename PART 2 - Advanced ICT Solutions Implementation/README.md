# 🏢 Part 2: Implementacje Zaawansowanych Rozwiązań Teleinformatycznych (Advanced ICT Solutions)

---

## 🇵🇱 Wersja Polska

### O projekcie (Semestr Bieżący)

Niniejszy katalog dokumentuje zaawansowane scenariusze laboratoriów realizowane w ramach przedmiotu **Implementacje zaawansowanych rozwiązań teleinformatycznych**. Projekty skupiają się na budowie kompleksowych, odpornych na awarie sieci korporacyjnych (Enterprise) połączonych z segmentami rozległymi WAN, technologiami przełączania warstwy 2/3, zaawansowanym routingu (IGP oraz eBGP), tunelowaniu VPN oraz mechanizmach brzegowych i translacji adresów (NAT).

### Architektura i Konwencja Adresacji (Baza Projektowa)

Wszystkie tegoroczne laboratoria bazują na spójnej, w pełni unikalnej topologii bazowej (`exc_00_topology_preparation`), która integruje:

* **Segment Local Enterprise:** Prywatna pula adresowa klasy A (`10.50.0.0/16`) z podziałem na VLAN-y użytkowników (VLAN 10, 20), sieć IoT (VLAN 30) oraz administrację (VLAN 99), a także publiczny segment serwerowy (`85.100.10.0/27`).
* **Redundancja i Switchowanie:** Konfiguracja protokołu STP z optymalizacją korzeni (Root Primary/Secondary) oraz łącza agregowanego LACP (EtherChannel) na przełącznikach wielowarstwowych Cisco Catalyst 3650. Wdrożenie redundancji bramy domyślnej w architekturze HSRP (Hot Standby Router Protocol).
* **Segment WAN / Service Provider:** Sieć wielodostępowa oparta na chmurze Frame Relay (`SW_Cloud`) z mapowaniem DLCI oraz łączach szeregowych PPP.
* **Segmenty Zewnętrzne i Brzegowe:** Sieć publiczna (`PUBLIC` z serwerem Cloud w puli `198.51.100.0/26`) oraz sieć zdalna (`Remote` z operatorem NAT na routerie brzegowym obsługującym podsieć `172.25.10.0/24`).

### Katalog Laboratoriów / Modułów

* **\[Lab 00\] Przygotowanie Topologii i Adresacji Bazowej (`exc_00_topology_preparation`)** Inicjalizacja i pełne okablowanie demonstracyjnej topologii sieci rozległej. Zaprojektowanie i wdrożenie unikalnego schematu adresacji IPv4 (prywatnej i publicznej), konfiguracja subinterfejsów 802.1Q, serwerów DHCP na routerach bramowych, protokołu HSRP, statycznego mapowania Frame Relay oraz translacji NAT Overload dla sieci zdalnej.
* **\[Lab 01\] Routing Statyczny i Redundancja Ścieżek (`exc_01_static_routing_redundancy`)** Konfiguracja statycznego routingu End-to-End z wykorzystaniem pływających tras statycznych (`AD 201`) dla zapewnienia automatycznego przełączania na ścieżkę zapasową w razie awarii operatora, zabezpieczenie przed pętlami routingu przy pomocy interfejsu `Null0` oraz zestawienie symetrycznego ruchu powrotnego w sieci ISP.
* **\[Lab 02\] Wdrażanie Routingu Dynamicznego EIGRP (`exc_02_eigrp_routing`)** Wdrożenie dynamicznego routingu EIGRP (AS 1) z ręcznym zestawianiem sąsiedztwa w sieci Frame Relay (NBMA), konfiguracją interfejsów pasywnych, optymalizacją metryki poprzez modyfikację parametru `delay` w celu wymuszenia deterministycznej ścieżki głównej oraz ręczną sumaryzacją tras korporacyjnych na routerach `EdgeRT1/2`.
* **\[Lab 03\] Integracja Technik Routingu w Sieci Internet (`exc_03_routing_integration`)** Podział topologii na niezależne domeny routingu (OSPF Area 0 w Enterprise, routing statyczny z ochroną `Null0` na styku z ISP, EIGRP 1 w WAN, EIGRP 11 w PUBLIC) połączone za pomocą redystrybucji tras. Strojenie kosztów OSPF i metryk EIGRP, optymalizacja timerów Hello w Frame Relay oraz pełne testy przełączania awaryjnego.
* **\[Lab 04\] Implementacja Sieci VPN Opartej o Tunele GRE (`exc_04_gre_vpn`)** Wdrożenie redundantnych tuneli GRE (`172.30.10.0/27`) łączących sieć Enterprise z oddziałem zdalnym `Remote` (w domenie OSPF 1, z obejściem ograniczeń NAT i inżynierią kosztów dla ścieżki głównej `EdgeRT1`) oraz segment `ServPub` z siecią `Cloud` (w domenie EIGRP 11, z ochroną przed pętlą rekurencyjną i selektywną redystrybucją tras statycznych).
* **\[Lab 05\] Implementacja Protokołu eBGP (`exc_05_ebgp`)** Podział zmodyfikowanej topologii bazowej na cztery niezależne systemy autonomiczne (AS 24848, AS 1001, AS 2002, AS 3915) z osobnymi domenami IGP (`OSPF 1`, `OSPF 1001`, `EIGRP 1`). Zestawienie czterech sesji eBGP, dwukierunkowa redystrybucja tras BGP ↔ IGP, strojenie dystansu administracyjnego (`distance eigrp 90 15`) na `ISP04` oraz pełna weryfikacja komunikacji *End-to-End*, *Gate-to-Gate* i przełączania awaryjnego między operatorami.

---

## 🇪🇳 English Version

### About the Project (Current Semester)

This directory documents advanced laboratory scenarios implemented as part of the **Advanced ICT Solutions Implementation** course. The projects focus on building comprehensive, fault-tolerant Enterprise networks integrated with WAN wide-area segments, Layer 2/3 switching technologies, advanced routing (IGP and eBGP), VPN tunneling, edge mechanisms, and Network Address Translation (NAT).

### Architecture & Addressing Convention (Base Topology)

All projects in this semester are built upon a consistent, fully custom base topology (`exc_00_topology_preparation`) integrating:

* **Local Enterprise Segment:** Private Class A address space (`10.50.0.0/16`) subdivided into user VLANs (VLAN 10, 20), IoT segment (VLAN 30), administration (VLAN 99), and a public server block (`85.100.10.0/27`).
* **Redundancy & Switching:** STP root optimization (Root Primary/Secondary) and LACP aggregated links (EtherChannel) on Cisco Catalyst 3650 multilayer switches. Implementation of default gateway redundancy via HSRP (Hot Standby Router Protocol).
* **WAN / Service Provider Segment:** Multi-access network utilizing a Frame Relay cloud (`SW_Cloud`) with DLCI mapping and serial PPP links.
* **External & Edge Segments:** Public network (`PUBLIC` with a Cloud server in `198.51.100.0/26`) and Remote network (`Remote` utilizing NAT translation on an edge router serving `172.25.10.0/24`).

### Project / Lab Catalog

* **\[Lab 00\] Topology Preparation & Base Addressing (`exc_00_topology_preparation`)** Initialization and complete physical/logical cabling of a WAN demonstration topology. Designing and deploying a custom IPv4 addressing scheme (private & public), configuring 802.1Q subinterfaces, gateway DHCP servers, HSRP redundancy, static Frame Relay mapping, and NAT Overload for remote branch access.
* **\[Lab 01\] Static Routing & Path Redundancy (`exc_01_static_routing_redundancy`)** Configuring End-to-End static routing utilizing floating static routes (`AD 201`) for automatic backup path failover during ISP outages, implementing `Null0` blackhole routes for loop prevention, and establishing symmetric return routing across the provider backbone.
* **\[Lab 02\] Dynamic Routing with EIGRP (`exc_02_eigrp_routing`)** Deploying EIGRP (AS 1) dynamic routing with manual neighbor adjacencies over Frame Relay (NBMA), passive interfaces, path metric engineering via `delay` tuning to enforce deterministic primary-path forwarding, and manual Enterprise route summarization on `EdgeRT1/2`.
* **\[Lab 03\] Integration of Routing Techniques (`exc_03_routing_integration`)** Segmenting the topology into independent routing domains (OSPF Area 0 in Enterprise, static routing with `Null0` loop prevention at the ISP edge, EIGRP 1 in WAN, EIGRP 11 in PUBLIC) integrated via route redistribution. Tuning OSPF costs, EIGRP redistribution metrics, and Frame Relay Hello timers with full failover validation.
* **\[Lab 04\] GRE-VPN Tunnel Implementation (`exc_04_gre_vpn`)** Deploying redundant GRE tunnels (`172.30.10.0/27`) interconnecting Enterprise with the NAT-ed `Remote` branch (integrated into OSPF 1 with cost engineering enforcing `EdgeRT1` as primary) and `ServPub` with `Cloud` (integrated into EIGRP 11 with recursive routing loop prevention and selective static route redistribution).
* **\[Lab 05\] eBGP Protocol Implementation (`exc_05_ebgp`)** Segmenting the adapted base topology into four independent Autonomous Systems (AS 24848, AS 1001, AS 2002, AS 3915) running isolated IGPs (`OSPF 1`, `OSPF 1001`, `EIGRP 1`). Establishing four eBGP peerings, bidirectional BGP ↔ IGP redistribution, Administrative Distance tuning (`distance eigrp 90 15`) on `ISP04`, and full validation of *End-to-End*, *Gate-to-Gate*, and inter-AS failover scenarios.