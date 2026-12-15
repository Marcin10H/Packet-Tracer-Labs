# Lab 03: Integracja Technik Routingu w Sieci Internet (Routing Integration & Redistribution)

---

## 🇵🇱 Wersja Polska

### Opis projektu

Implementacja realistycznego modelu sieci rozległej (Internetu) podzielonej na niezależne domeny routingu, połączone ze sobą za pomocą **redystrybucji tras** oraz routingu statycznego. W oparciu o topologię bazową (`exc_00_topology_preparation`) wdrożono osobne protokoły IGP w poszczególnych segmentach: **OSPFv2 (Area 0)** w sieci korporacyjnej (Local Enterprise), **routing statyczny** na styku z operatorem, **EIGRP (AS 1)** w szkielecie WAN, **EIGRP (AS 11)** w segmencie usług publicznych (PUBLIC) oraz **NAT z trasą domyślną** w oddziale zdalnym (Remote).

### Kluczowe zadania i protokoły

* **OSPFv2 (Area 0) w Local Enterprise:** Konfiguracja jednoobszarowego routingu OSPF (proces 1) na routerach `GateRT1/2` oraz `EdgeRT1/2` z wyznaczeniem unikalnych `router-id`, spasywowaniem interfejsów LAN oraz rozgłaszaniem trasy domyślnej (`default-information originate`).
* **Routing Statyczny i Ochrona przed Pętlami (`Null0`):** Połączenie domen Enterprise i WAN za pomocą tras statycznych z redystrybucją na `ISP01/02` do procesu `EIGRP 1` oraz wdrożeniem tras odrzucających `Null0` na routerach `EdgeRT1/2` dla zsumaryzowanych bloków adresowych (`10.50.0.0/16`, `85.100.10.0/26`).
* **EIGRP 1 (WAN) oraz EIGRP 11 (PUBLIC) z Redystrybucją:** Konfiguracja szkieletu WAN (`ISP01–04`) w domenie `EIGRP 1` z ręcznym sąsiedztwem w chmurze Frame Relay (`SW_Cloud`) oraz segmentu `PUBLIC` (`ISP03`, `GateRT3`) w domenie `EIGRP 11`. Zestawienie obustronnej redystrybucji na `ISP03` z precyzyjnym rozdzieleniem domen i strojeniem metryki w celu eliminacji pętli redystrybucji.
* **Inżynieria Ruchu i Optymalizacja Kosztów:** Wymuszenie deterministycznej ścieżki głównej (`GateRT1` -> `EdgeRT1` -> `ISP01` -> `ISP03` -> `GateRT3`) poprzez manipulację kosztem OSPF (`ip ospf cost 10`), pływające trasy domyślne (`AD 120`) na `GateRT1/2` (obejście ograniczenia Packet Tracera dla tras `O*E2`) oraz podniesienie opóźnienia metryki redystrybucji na `ISP02`.
* **Optymalizacja Zbieżności i Testy Failover:** Skrócenie interwału Hello (`ip hello-interval eigrp 1 5`) na łączach Frame Relay oraz weryfikacja ciągłości komunikacji (`ping -t`, `tracert`) przy symulowanych awariach węzłów `GateRT1`, `GateRT2` i `ISP01` (wraz z analizą zmiany `TTL` ze `123` na `122`).

**Topologia:** ![Screenshot](./exc_03_routing_integration.png)

---

## 🇪🇳 English Version

### Project Description

Implementation of a realistic wide-area network (Internet) model segmented into independent routing domains integrated via **route redistribution** and static routing. Built upon the baseline topology (`exc_00_topology_preparation`), the project deploys distinct IGP protocols per segment: **OSPFv2 (Area 0)** in Local Enterprise, **static routing** at the Enterprise–ISP boundary, **EIGRP (AS 1)** across the WAN backbone, **EIGRP (AS 11)** in the PUBLIC segment, and **NAT with a default static route** in the Remote branch.

### Key Tasks & Protocols

* **OSPFv2 (Area 0) in Local Enterprise:** Configuring single-area OSPF (Process 1) on `GateRT1/2` and `EdgeRT1/2` with unique `router-id` values, passive LAN interfaces, and default route origination (`default-information originate`).
* **Static Routing & Loop Prevention (`Null0`):** Interconnecting Enterprise and WAN domains via static routes redistributed into `EIGRP 1` on `ISP01/02`, paired with `Null0` blackhole routes on `EdgeRT1/2` for summarized Enterprise blocks (`10.50.0.0/16`, `85.100.10.0/26`).
* **EIGRP 1 (WAN) & EIGRP 11 (PUBLIC) Redistribution:** Deploying `EIGRP 1` across the WAN core (`ISP01–04`) with manual NBMA neighbor adjacencies over Frame Relay (`SW_Cloud`), and `EIGRP 11` in the `PUBLIC` domain (`ISP03`, `GateRT3`). Implementing mutual redistribution on `ISP03` with strict domain separation and metric tuning to prevent redistribution loops.
* **Traffic Engineering & Metric Optimization:** Enforcing deterministic primary-path forwarding (`GateRT1` -> `EdgeRT1` -> `ISP01` -> `ISP03` -> `GateRT3`) using OSPF interface cost tuning (`ip ospf cost 10`), floating static default routes (`AD 120`) on `GateRT1/2` (addressing Packet Tracer's `O*E2` tie-breaker limitation), and elevated redistribution delay on `ISP02`.
* **Convergence Tuning & Failover Testing:** Tuning EIGRP Hello intervals (`ip hello-interval eigrp 1 5`) on Frame Relay links and validating End-to-End failover (`ping -t`, `tracert`) during simulated outages of `GateRT1`, `GateRT2`, and `ISP01` (observing `TTL` shift from `123` to `122`).

**Topologia:** ![Screenshot](./exc_03_routing_integration.png)