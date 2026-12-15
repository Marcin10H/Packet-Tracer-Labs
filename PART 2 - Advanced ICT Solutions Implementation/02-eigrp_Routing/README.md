# Lab 02: Wdrażanie Routingu Dynamicznego EIGRP (Dynamic Routing with EIGRP)

---

## 🇵🇱 Wersja Polska 

### Opis projektu
Migracja sieci rozległej z routingu statycznego na zaawansowany protokół routingu dynamicznego **EIGRP (AS 1)** wykorzystujący algorytm DUAL. Projekt obejmuje wdrożenie dynamicznej wymiany tras na 9 routerach w topologii redundantnej (z zachowaniem domyślnej trasy statycznej dla oddziału zdalnego `GateRT4`), inżynierię ruchu poprzez manipulację metryką opóźnienia oraz ręczną sumaryzację tras na granicy sieci korporacyjnej.

### Kluczowe zadania i protokoły
- **Konfiguracja Protokołu EIGRP (AS 1):** Uruchomienie procesu EIGRP na routerach `GateRT1/2`, `EdgeRT1/2`, `ISP01–04` oraz `GateRT3` z wyłączeniem automatycznej sumaryzacji (`no auto-summary`), ustawieniem unikalnych identyfikatorów `eigrp router-id` i rozgłoszeniem podsieci za pomocą masek blankietowych (wildcard masks).
- **Bezpieczeństwo i Interfejsy Pasywne (`passive-interface`):** Zablokowanie wysyłania pakietów EIGRP Hello w stronę sieci dostępowych LAN (`User01`, `User02`, `IoT`, `Admins`, `ServPub`), sieci `PUBLIC` oraz łącza z routerem oddziału zdalnego `GateRT4`.
- **EIGRP w Środowisku NBMA (Frame Relay):** Ręczne zestawienie sąsiedztwa za pomocą polecenia `neighbor` na interfejsach `Serial0/0/1` routerów `ISP01`, `ISP02` oraz `ISP04` pracujących w chmurze `SW_Cloud` (`194.20.50.0/25`).
- **Optymalizacja Metryki i Inżynieria Ruchu (`delay`):** Modyfikacja parametru opóźnienia (`delay`) na interfejsach `GigabitEthernet` prowadzących do urządzeń zapasowych (`GateRT2`, `EdgeRT2`), eliminująca równoważenie obciążenia (ECMP) i wymuszająca deterministyczny przepływ pakietów ścieżką główną (`GateRT1` -> `EdgeRT1` -> `ISP01` -> `ISP03` -> `GateRT3`).
- **Ręczna Sumaryzacja Tras (`ip summary-address eigrp`):** Agregacja wewnętrznych podsieci korporacyjnych (`10.50.0.0/16` oraz `85.100.10.0/26`) na wychodzących interfejsach `Serial0/0/0` routerów `EdgeRT1` i `EdgeRT2`, znacząco redukująca rozmiar tablic routingu w sieci szkieletowej ISP oraz na `GateRT3`.
- **Testy Konwergencji DUAL przy Awariach:** Weryfikacja automatycznego przełączania ruchu na ścieżki zapasowe przy symulowanych awariach węzłów (`GateRT1`, `EdgeRT1`, `ISP01`) oraz pojedynczych łączy (wraz z analizą zmiany parametru TTL).

**Topologia:**
![Screenshot](./exc_02_eigrp_routing.png)

---

## 🇪🇳 English Version 

### Project Description
Migration of the enterprise wide-area network from static routing to the **EIGRP (AS 1)** dynamic routing protocol powered by the DUAL algorithm. The project covers dynamic route exchange across 9 routers in a redundant topology (retaining a default static route on the remote branch router `GateRT4`), traffic engineering via interface delay tuning, and manual route summarization at the Enterprise network boundary.

### Key Tasks & Protocols
- **EIGRP Process Configuration (AS 1):** Deploying EIGRP across `GateRT1/2`, `EdgeRT1/2`, `ISP01–04`, and `GateRT3` with `no auto-summary`, unique `eigrp router-id` assignments, and precise network advertisements using wildcard masks.
- **Passive Interfaces (`passive-interface`):** Suppressing EIGRP Hello packets toward end-user LAN segments (`User01`, `User02`, `IoT`, `Admins`, `ServPub`), the `PUBLIC` network, and the link facing the remote branch router `GateRT4`.
- **EIGRP over NBMA (Frame Relay):** Manually establishing neighbor adjacencies via the `neighbor` command on `Serial0/0/1` interfaces of `ISP01`, `ISP02`, and `ISP04` within the `SW_Cloud` Frame Relay network (`194.20.50.0/25`).
- **Metric Optimization & Traffic Engineering (`delay`):** Tuning the interface `delay` parameter on `GigabitEthernet` links facing backup nodes (`GateRT2`, `EdgeRT2`) to eliminate unequal/equal-cost load balancing and enforce deterministic routing along the primary path (`GateRT1` -> `EdgeRT1` -> `ISP01` -> `ISP03` -> `GateRT3`).
- **Manual Route Summarization (`ip summary-address eigrp`):** Summarizing internal Enterprise subnets (`10.50.0.0/16` and `85.100.10.0/26`) outbound on `Serial0/0/0` of `EdgeRT1` and `EdgeRT2`, reducing routing table entries across the ISP core and on `GateRT3`.
- **DUAL Failover & Convergence Testing:** Validating rapid route reconvergence during simulated node failures (`GateRT1`, `EdgeRT1`, `ISP01`) and individual link outages, including TTL hop-count verification.

**Topologia:**
![Screenshot](./exc_02_eigrp_routing.png)
