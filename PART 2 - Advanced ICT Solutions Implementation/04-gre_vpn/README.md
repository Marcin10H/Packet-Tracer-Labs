# Lab 04: Implementacja Sieci VPN Opartej o Tunele GRE (GRE-VPN Tunnels)

---

## 🇵🇱 Wersja Polska

### Opis projektu

Rozbudowa w pełni zintegrowanej topologii z **Lab 03** (`exc_03_routing_integration`) o redundantne sieci prywatne **VPN** realizowane za pomocą protokołu tunelowania **GRE (Generic Routing Encapsulation)**. Na potrzeby wirtualnych łączy punkt-punkt zarezerwowano dedykowaną pulę adresową **`172.30.10.0/27`**, podzieloną na cztery podsieci `/30` (`Tunnel1`–`Tunnel4`). Rozwiązanie umożliwia dwustronną komunikację z oddziałem zdalnym za translacją NAT (`Remote`) oraz wydzielony, bezpieczny logicznie kanał między serwerem publicznym (`ServPub`) a chmurą (`Cloud`).

### Kluczowe zadania i protokoły

* **Redundantne Tunele GRE `Enterprise` ↔ `Remote` (`Tunnel1`, `Tunnel2`):** Zestawienie dwóch niezależnych tuneli pomiędzy routerami brzegowymi `EdgeRT1`/`EdgeRT2` a routerem `GateRT4`, eliminujące ograniczenie jednostronnej inicjacji ruchu wynikające z NAT Overload na `GateRT4`.
* **Integracja z OSPF 1 (Area 0) i Inżynieria Ruchu (Wyzwanie):** Uruchomienie procesu `OSPF 1` na `GateRT4` z ręcznym spasywowaniem interfejsów fizycznych (`Gi0/0`, `Gi0/1`) oraz aktualizacją konfiguracji na `EdgeRT1/2` (obejście braku obsługi `no passive-interface Tunnel` w Packet Tracerze). Wymuszenie deterministycznej ścieżki głównej (`GateRT1` → `EdgeRT1` → `Tunnel1`) poprzez podniesienie kosztu OSPF (`ip ospf cost 50`) na fizycznych interfejsach `GigabitEthernet` routera `EdgeRT2` (obejście braku obsługi `ip ospf cost` i `bandwidth` na interfejsach `Tunnel`).
* **Redundantne Tunele GRE `ServPub` ↔ `Cloud` (`Tunnel3`, `Tunnel4`) w EIGRP 11:** Zestawienie tuneli między `EdgeRT1`/`EdgeRT2` a `GateRT3` oraz włączenie ich do domeny `EIGRP 11`.
* **Ochrona przed Pętlą Rekurencyjną i Warunkowa Redystrybucja `ServPub`:** Zablokowanie błędu *recursive routing* za pomocą dokładnych tras statycznych `/30` do sieci stykowej `198.51.100.64/30` na `EdgeRT1/2`. Zastosowanie tras statycznych do `85.100.10.0/27` redystrybuowanych do `EIGRP 11` ze zróżnicowanym opóźnieniem metryki (`15000` na `EdgeRT1`, `20000` na `EdgeRT2`), aby rozgłaszać wyłącznie segment `ServPub` z preferencją `Tunnel3` bez naruszania tras prywatnych przez `ISP03`.
* **Weryfikacja i Testy Failover:** Potwierdzenie skróconych, 4-skokowych tras tunelowych (`tracert`, `ping`) z `User01` do `User03` (`172.25.10.2`) oraz z `SERVER` do `CLOUD` (`198.51.100.10`), a także płynnego przełączania awaryjnego na `EdgeRT2` (`Tunnel2` i `Tunnel4`) podczas symulowanej awarii `EdgeRT1`.

**Topologia:** ![Screenshot](./exc_04_gre_vpn.png)

---

## 🇪🇳 English Version

### Project Description

Extension of the fully integrated **Lab 03** topology (`exc_03_routing_integration`) with redundant **VPN** networks built on **GRE (Generic Routing Encapsulation)** tunnels. A dedicated address block **`172.30.10.0/27`** was reserved and subnetted into four `/30` point-to-point links (`Tunnel1`–`Tunnel4`). The deployment enables full bidirectional communication with the NAT-ed `Remote` branch and establishes a dedicated logical path between the public server segment (`ServPub`) and the `Cloud` network.

### Key Tasks & Protocols

* **Redundant GRE Tunnels `Enterprise` ↔ `Remote` (`Tunnel1`, `Tunnel2`):** Establishing dual GRE tunnels between `EdgeRT1`/`EdgeRT2` and `GateRT4`, bypassing the unidirectional NAT Overload restriction on `GateRT4` to allow Enterprise hosts to initiate connections to `Remote`.
* **OSPF 1 (Area 0) Integration & Traffic Engineering (Challenge):** Enabling `OSPF 1` on `GateRT4` with manually passivated physical interfaces (`Gi0/0`, `Gi0/1`) and updating `EdgeRT1/2` (working around Packet Tracer's lack of `no passive-interface Tunnel` support). Enforcing the primary path (`GateRT1` → `EdgeRT1` → `Tunnel1`) by raising OSPF cost (`ip ospf cost 50`) on `EdgeRT2`'s physical `GigabitEthernet` interfaces (working around unsupported `ip ospf cost` and `bandwidth` commands on `Tunnel` interfaces).
* **Redundant GRE Tunnels `ServPub` ↔ `Cloud` (`Tunnel3`, `Tunnel4`) in EIGRP 11:** Deploying GRE tunnels between `EdgeRT1`/`EdgeRT2` and `GateRT3` and integrating them into the `EIGRP 11` routing domain.
* **Recursive Routing Prevention & Selective `ServPub` Redistribution:** Preventing tunnel recursive routing loops via static `/30` routes to `198.51.100.64/30` on `EdgeRT1/2`. Implementing static routes to `85.100.10.0/27` redistributed into `EIGRP 11` with differentiated delay metrics (`15000` on `EdgeRT1`, `20000` on `EdgeRT2`) to advertise only the `ServPub` subnet with `Tunnel3` preference without disrupting private routes via `ISP03`.
* **Verification & Failover Testing:** Validating 4-hop tunneled paths (`tracert`, `ping`) from `User01` to `User03` (`172.25.10.2`) and from `SERVER` to `CLOUD` (`198.51.100.10`), along with automatic failover to `EdgeRT2` (`Tunnel2` and `Tunnel4`) during a simulated `EdgeRT1` outage.

**Topologia:** ![Screenshot](./exc_04_gre_vpn.png)