# Lab 05: Implementacja Protokołu eBGP (External Border Gateway Protocol)

---

## 🇵🇱 Wersja Polska

### Opis projektu

Implementacja routingu międzyautonomicznego **eBGP** na zmodyfikowanej topologii bazowej z **Lab 00** (`exc_00_topology_preparation`). Sieć została podzielona na cztery niezależne systemy autonomiczne (**AS 24848** – *Local Enterprise*, **AS 1001** – *Górny ISP*, **AS 2002** – *Dolny ISP*, **AS 3915** – *PUBLIC*), w których zestawiono sesje eBGP, dwukierunkową redystrybucję z protokołami IGP oraz pełną redundancję tras z automatycznym przełączaniem awaryjnym.

### Kluczowe zadania i protokoły

* **Dostosowanie topologii (Part 0):** Usunięcie łączy `ISP01–SW_Cloud` oraz `ISP03–ISP04` i utworzenie bezpośredniego połączenia szeregowego PPP `ISP04–GateRT3` z wykorzystaniem podsieci `194.20.50.132/30`.
* **Niezależne domeny IGP (Part 1):**
  * **AS 24848 (`Enterprise`):** Konfiguracja `OSPF 1` (bez statycznych tras domyślnych) z podniesionym kosztem (`ip ospf cost 10`) na łączach do `EdgeRT2`, wymuszającym wybór głównego routera brzegowego `EdgeRT1`.
  * **AS 1001 (`ISP01`, `ISP03`):** Niezależny proces `OSPF 1001` ze spasywowanymi interfejsami brzegowymi i rozgłaszaniem łączy stykowych.
  * **AS 2002 (`ISP02`, `ISP04`):** Routing `EIGRP 1` przez chmurę Frame Relay (`SW_Cloud`) ze spasywowanymi portami do sąsiednich AS oraz statyczna trasa domyślna na `GateRT4`.
* **Sesje sąsiedztwa i rozgłaszanie sieci eBGP (Part 2 & 3):** Zestawienie 4 relacji eBGP (`EdgeRT1–ISP01`, `EdgeRT2–ISP02`, `GateRT3–ISP03`, `GateRT3–ISP04`) z odpowiednim doborem `bgp router-id` (niższe ID na `ISP03` niż na `ISP04` dla preferencji AS 1001). Rozgłoszenie sieci publicznych `ServPub` (`85.100.10.0/27`) oraz `PUBLIC` (`198.51.100.0/26`).
* **Redystrybucja BGP ↔ IGP i finalizacja routingu (Part 4 & 5):** Dwukierunkowa redystrybucja tras na routerach brzegowych ISP (`OSPF 1001` z metryką `200`, wyższą niż koszt `128` łącza `EdgeRT1–ISP01`; `EIGRP 1` z metryką `1544 200 255 1 1500`) oraz redystrybucja BGP do `OSPF 1` na `EdgeRT1` (`metric 10`) i `EdgeRT2` (`metric 50`). Uzupełnienie tablic o podsieci stykowe WAN (`85.100.12.0/30`, `85.100.12.4/30`, `194.20.50.136/30`) oraz łącza wewnętrzne (`85.100.10.32/30`, `85.100.10.36/30`) dla komunikacji *Gate-to-Gate*.
* **Inżynieria dystansu administracyjnego i testy Failover (Part 6):** Obniżenie dystansu dla tras zewnętrznych EIGRP na `ISP04` (`distance eigrp 90 15`), aby ruch z `User03` do `SERVER` wybierał krótszą drogę przez AS 2002 zamiast eBGP (`AD 20`). Pełna weryfikacja komunikacji *End-to-End* (`SERVER ↔ CLOUD`, `User03 ↔ SERVER`), *Gate-to-Gate* (`GateRT1 ↔ GateRT3`) oraz testów awarii łączy `ISP01–ISP03` i `ISP02–ISP04` wraz z powrotem na ścieżki główne.

**Topologia:** ![Screenshot](./exc_05_ebgp.png)

---

## 🇪🇳 English Version

### Project Description

Implementation of inter-domain **eBGP** routing built on a modified **Lab 00** base topology (`exc_00_topology_preparation`). The network is segmented into four independent Autonomous Systems (**AS 24848** – *Local Enterprise*, **AS 1001** – *Upper ISP*, **AS 2002** – *Lower ISP*, **AS 3915** – *PUBLIC*), integrating eBGP peering, bidirectional BGP-to-IGP redistribution, and full path redundancy with automatic failover.

### Key Tasks & Protocols

* **Topology Adaptation (Part 0):** Removing the `ISP01–SW_Cloud` and `ISP03–ISP04` links and establishing a direct PPP serial link between `ISP04` and `GateRT3` reusing the `194.20.50.132/30` subnet.
* **Independent IGP Domains (Part 1):**
  * **AS 24848 (`Enterprise`):** Deploying `OSPF 1` (without static default routes) with increased cost (`ip ospf cost 10`) on links toward `EdgeRT2` to enforce `EdgeRT1` as the primary edge router.
  * **AS 1001 (`ISP01`, `ISP03`):** Configuring an isolated `OSPF 1001` domain with passive edge interfaces and transit link advertisements.
  * **AS 2002 (`ISP02`, `ISP04`):** Deploying `EIGRP 1` over the Frame Relay cloud (`SW_Cloud`) with passive inter-AS interfaces and a static default route on `GateRT4`.
* **eBGP Peering & Prefix Advertisement (Part 2 & 3):** Establishing 4 eBGP sessions (`EdgeRT1–ISP01`, `EdgeRT2–ISP02`, `GateRT3–ISP03`, `GateRT3–ISP04`) with deterministic `bgp router-id` assignment (lower ID on `ISP03` than `ISP04` to prefer AS 1001). Advertising `ServPub` (`85.100.10.0/27`) and `PUBLIC` (`198.51.100.0/26`) prefixes.
* **BGP ↔ IGP Redistribution & Routing Finalization (Part 4 & 5):** Bidirectional redistribution across ISP domains (`OSPF 1001` with `metric 200` > `128` cost of `EdgeRT1–ISP01`; `EIGRP 1` with `metric 1544 200 255 1 1500`) and BGP redistribution into `OSPF 1` on `EdgeRT1` (`metric 10`) and `EdgeRT2` (`metric 50`). Advertising WAN transit links (`85.100.12.0/30`, `85.100.12.4/30`, `194.20.50.136/30`) and internal transit subnets (`85.100.10.32/30`, `85.100.10.36/30`) for full *Gate-to-Gate* reachability.
* **Administrative Distance Tuning & Failover Validation (Part 6):** Adjusting external EIGRP Administrative Distance on `ISP04` (`distance eigrp 90 15`) so `User03` → `SERVER` traffic prefers the direct AS 2002 path over eBGP (`AD 20`). Validating *End-to-End* (`SERVER ↔ CLOUD`, `User03 ↔ SERVER`), *Gate-to-Gate* (`GateRT1 ↔ GateRT3`), and link failure recovery for both `ISP01–ISP03` and `ISP02–ISP04`.

**Topology:** ![Screenshot](./exc_05_ebgp.png)