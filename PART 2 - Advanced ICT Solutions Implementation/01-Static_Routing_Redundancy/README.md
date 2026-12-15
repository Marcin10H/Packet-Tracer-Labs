# Lab 01: Routing Statyczny i Redundancja Ścieżek (Static Routing & Path Redundancy)

---

## 🇵🇱 Wersja Polska 

### Opis projektu
Wdrożenie kompletnego routingu statycznego IPv4 z pełną redundancją ścieżek w oparciu o topologię bazową (`exc_00_topology_preparation`). Celem laboratorium było zapewnienie ciągłości komunikacji między siecią korporacyjną (Local Enterprise), segmentem usług publicznych (PUBLIC) oraz oddziałem zdalnym (Remote) przy jednoczesnym podziale na trasę podstawową oraz automatycznie aktywowaną trasę zapasową na wypadek awarii łączy lub routerów operatora.

### Kluczowe zadania i protokoły
- **Routing Statyczny End-to-End:** Skonfigurowanie tras statycznych łączących wewnętrzne podsieci korporacyjne (`10.50.0.0/16` oraz `85.100.10.0/26`) z siecią publiczną (`198.51.100.0/26`) i oddziałem zdalnym (`172.25.10.0/24` za translacją NAT na `GateRT4`).
- **Pływające Trasy Statyczne (Floating Static Routes):** Implementacja tras zapasowych z podwyższonym dystansem administracyjnym (`AD 201`) na routerach brzegowych (`GateRT1/2`, `EdgeRT1/2`) oraz szkieletowych operatora (`ISP03/04`), gwarantujących automatyczny failover z trasy głównej (`GateRT1` -> `EdgeRT1` -> `ISP01` -> `ISP03`) na zapasową (`GateRT2` -> `EdgeRT2` -> `ISP02` -> `ISP04` -> `ISP03`).
- **Zapobieganie Pętlom Routingu (`Null0`):** Wdrożenie tras odrzucających (blackhole routes) skierowanych na interfejs `Null0` na routerach `EdgeRT1/2` dla zsumaryzowanych bloków adresowych, eliminujących ryzyko powstawania pętli pakietów dla nieużywanych podsieci.
- **Symetria Ruchu w Sieci Operatora (ISP):** Konfiguracja dwukierunkowego routingu powrotnego przez sieć Frame Relay (`SW_Cloud`, `194.20.50.0/25`) między węzłami `ISP01`, `ISP02` i `ISP04`, zapewniająca poprawny powrót pakietów w trybie awaryjnym.
- **Weryfikacja Failover i Konwergencji:** Przeprowadzenie testów ciągłości transmisji (`ping -t`, `tracert`) podczas symulowanej awarii głównego routera operatora (`ISP01`).

**Topologia:**
![Screenshot](./exc_01_static_routing_redundancy.png)

---

## 🇪🇳 English Version 

### Project Description
Deployment of complete IPv4 static routing with full path redundancy built upon the baseline topology (`exc_00_topology_preparation`). The primary objective was to ensure uninterrupted End-to-End communication across the Enterprise network, the PUBLIC segment, and the Remote branch while separating traffic into a primary path and an automatic backup path triggered during link or provider node failures.

### Key Tasks & Protocols
- **End-to-End Static Routing:** Configuring static routes connecting internal Enterprise subnets (`10.50.0.0/16` and `85.100.10.0/26`) with the public segment (`198.51.100.0/26`) and the remote branch (`172.25.10.0/24` behind NAT on `GateRT4`).
- **Floating Static Routes:** Implementing backup routes with an elevated Administrative Distance (`AD 201`) on edge routers (`GateRT1/2`, `EdgeRT1/2`) and provider gateways (`ISP03/04`), ensuring seamless failover from the primary path (`GateRT1` -> `EdgeRT1` -> `ISP01` -> `ISP03`) to the backup path (`GateRT2` -> `EdgeRT2` -> `ISP02` -> `ISP04` -> `ISP03`).
- **Routing Loop Prevention (`Null0`):** Deploying blackhole discard routes pointing to the `Null0` interface on `EdgeRT1/2` for summarized address blocks to prevent packet loops for unallocated subnets.
- **Symmetric ISP Return Routing:** Configuring bidirectional return paths across the Frame Relay cloud (`SW_Cloud`, `194.20.50.0/25`) between `ISP01`, `ISP02`, and `ISP04` to guarantee symmetric packet delivery during failover events.
- **Failover & Convergence Verification:** Validating traffic continuity (`ping -t`, `tracert`) during a simulated outage of the primary provider router (`ISP01`).

**Topologia:**
![Screenshot](./exc_01_static_routing_redundancy.png)
