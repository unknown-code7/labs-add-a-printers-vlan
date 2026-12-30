# 🖨️ Lab: Add a Printers VLAN (`vlan-add-printers`)

Documentação completa do laboratório **Add a Printers VLAN**, onde uma nova impressora de rede (`prn1`) foi integrada à **VLAN 40 (`Printers`)** no switch Layer 3 `sw1`, garantindo roteamento para a rede **Staff** e bloqueio de acesso a partir da rede **Guest** através da atualização da ACL estendida `GUEST-IN`.

## 📋 Cenário

> *"The office VLANs are working. A new printer, prn1, is plugged into Gi1/0/6 and already addressed for its new VLAN."*

### 🎯 Objetivos do Lab

1. Criar a **VLAN 40 (`Printers`)** e atribuir a porta `Gi1/0/6` a ela.
2. Criar e ativar a SVI **`Vlan40`** com o IP `10.0.40.1/24`.
3. Garantir que **Staff** (`VLAN 10`) consiga alcançar a `prn1` (`10.0.40.10`), enquanto **Guests** (`VLAN 20`) são bloqueados (atualizando a ACL `GUEST-IN`) sem perder o acesso HTTP ao `srv1`.
4. Salvar a configuração do switch (`copy running-config startup-config` / `write memory`).

---

## 🗺️ Topologia da Rede (Mermaid)

```mermaid
graph TB
    subgraph SW["Switch Layer 3: sw1 (SAS-2400-24T)"]
        SVI10["SVI Vlan10<br/>10.0.10.1/24<br/>(UP/UP)"]
        SVI20["SVI Vlan20<br/>10.0.20.1/24<br/>(UP/UP | ACL: GUEST-IN)"]
        SVI30["SVI Vlan30<br/>10.0.30.1/24<br/>(UP/UP)"]
        SVI40["SVI Vlan40 (Nova)<br/>10.0.40.1/24<br/>(UP/UP)"]
        SWCORE(("ip routing<br/>(Inter-VLAN)"))
        SVI10 --- SWCORE
        SVI20 --- SWCORE
        SVI30 --- SWCORE
        SVI40 --- SWCORE
    end

    subgraph V10["VLAN 10 — Staff (10.0.10.0/24)"]
        STAFF1["🖥️ staff1 (Windows)<br/>10.0.10.11"]
        STAFF2["🐧 staff2 (Linux)<br/>10.0.10.12"]
    end

    subgraph V20["VLAN 20 — Guest (10.0.20.0/24)"]
        GUEST1["🖥️ guest1 (Windows)<br/>10.0.20.11"]
        GUEST2["🐧 guest2 (Linux)<br/>10.0.20.12"]
    end

    subgraph V30["VLAN 30 — Servers (10.0.30.0/24)"]
        SRV1["🗄️ srv1 (Linux / Nginx 1.24.0)<br/>10.0.30.10<br/>MAC: 02:00:5e:10:00:05"]
    end

    subgraph V40["VLAN 40 — Printers (10.0.40.0/24)"]
        PRN1["🖨️ prn1 (Linux)<br/>10.0.40.10<br/>MAC: 02:00:5e:10:00:06"]
    end

    SW -- "Gi1/0/1 (Access V10)" --- STAFF1
    SW -- "Gi1/0/2 (Access V10)" --- STAFF2
    SW -- "Gi1/0/3 (Access V20)" --- GUEST1
    SW -- "Gi1/0/4 (Access V20)" --- GUEST2
    SW -- "Gi1/0/5 (Access V30)" --- SRV1
    SW -- "Gi1/0/6 (Access V40)" --- PRN1

    style SVI10 fill:#78350f,stroke:#f59e0b,stroke-width:2px,color:#fff
    style SVI20 fill:#831843,stroke:#ec4899,stroke-width:2px,color:#fff
    style SVI30 fill:#312e81,stroke:#818cf8,stroke-width:2px,color:#fff
    style SVI40 fill:#0f766e,stroke:#2dd4bf,stroke-width:2px,color:#fff
    style PRN1 fill:#115e59,stroke:#5eead4,stroke-width:2px,color:#fff
```

---

## 📊 Tabela de Endereçamento e Interfaces

| Dispositivo | SO / Função | Interface (`sw1`) | VLAN | Endereço IP | Gateway | Endereço MAC |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`staff1`** | Windows (Host) | `Gi1/0/1` | 10 (`Staff`) | `10.0.10.11/24` | `10.0.10.1` | — |
| **`staff2`** | Linux (Host) | `Gi1/0/2` | 10 (`Staff`) | `10.0.10.12/24` | `10.0.10.1` | — |
| **`guest1`** | Windows (Host) | `Gi1/0/3` | 20 (`Guest`) | `10.0.20.11/24` | `10.0.20.1` | — |
| **`guest2`** | Linux (Host) | `Gi1/0/4` | 20 (`Guest`) | `10.0.20.12/24` | `10.0.20.1` | — |
| **`srv1`** | Linux (Nginx 1.24.0) | `Gi1/0/5` | 30 (`Servers`) | `10.0.30.10/24` | `10.0.30.1` | `02:00:5e:10:00:05` |
| **`prn1`** | Linux (Impressora) | `Gi1/0/6` | 40 (`Printers`) | `10.0.40.10/24` | `10.0.40.1` | `02:00:5e:10:00:06` |

---

## 🛡️ Fluxo de Avaliação da ACL `GUEST-IN` (Mermaid)

```mermaid
flowchart TD
    PKT["Pacote vindo da VLAN 20 (Guest)<br/>entrando na SVI Vlan20"] --> R10{"10: permit tcp any<br/>host 10.0.30.10 eq www"}
    R10 -- "Match" --> ALLOW1["✅ PERMITIDO<br/>(HTTP para srv1)"]
    R10 -- "Não" --> R20{"20: deny ip any<br/>10.0.10.0/24"}
    R20 -- "Match" --> DENY1["❌ BLOQUEADO<br/>(Staff)"]
    R20 -- "Não" --> R30{"30: deny ip any<br/>10.0.30.0/24"}
    R30 -- "Match" --> DENY2["❌ BLOQUEADO<br/>(Servers)"]
    R30 -- "Não" --> R35{"35: deny ip any<br/>10.0.40.0/24 (NOVA)"}
    R35 -- "Match" --> DENY3["❌ BLOQUEADO<br/>(Printers)"]
    R35 -- "Não" --> R40{"40: permit ip any any"}
    R40 -- "Match" --> ALLOW2["✅ PERMITIDO<br/>(Demais tráfegos)"]

    style R35 fill:#7f1d1d,stroke:#ef4444,color:#fff
    style DENY3 fill:#991b1b,stroke:#f87171,color:#fff
    style ALLOW1 fill:#065f46,stroke:#10b981,color:#fff
```

---

## 📝 Passo a Passo e Evidências

### 1. Criação da VLAN 40, Porta de Acesso e SVI no `sw1`

Criação da VLAN 40 (`Printers`), atribuição da interface `GigabitEthernet1/0/6` e configuração da SVI `Vlan40`:

```text
sw1>en
sw1#conf t
sw1(config)#vlan 40
sw1(config-vlan)#name Printers
sw1(config-vlan)#ex
sw1(config)#int g1/0/6
sw1(config-if)#switchport access vlan 40
sw1(config-if)#ex
sw1(config)#int vlan 40
sw1(config-if)#ip address 10.0.40.1 255.255.255.0
sw1(config-if)#no sh
*Dec 29 23:49:19.502: %LINK-3-UPDOWN: Interface Vlan40, changed state to up
*Dec 29 23:49:19.502: %LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan40, changed state to up
```

Verificação de interfaces com `show ip int brief`:

```text
sw1#show ip int brief
Interface              IP-Address      OK? Method Status                Protocol
Vlan1                  unassigned      YES unset  administratively down down
Vlan10                 10.0.10.1       YES manual up                    up
Vlan20                 10.0.20.1       YES manual up                    up
Vlan30                 10.0.30.1       YES manual up                    up
Vlan40                 10.0.40.1       YES manual up                    up
GigabitEthernet1/0/1   unassigned      YES unset  up                    up
GigabitEthernet1/0/2   unassigned      YES unset  up                    up
GigabitEthernet1/0/3   unassigned      YES unset  up                    up
GigabitEthernet1/0/4   unassigned      YES unset  up                    up
GigabitEthernet1/0/5   unassigned      YES unset  up                    up
GigabitEthernet1/0/6   unassigned      YES unset  up                    up
```

### 2. Verificação da Impressora (`prn1`)

```text
student@prn1:~$ ip a
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 02:00:5e:10:00:06 brd ff:ff:ff:ff:ff:ff
    inet 10.0.40.10/24 brd 10.0.40.255 scope global eth0
```

### 3. Atualização da ACL `GUEST-IN`

Inserção da regra de bloqueio (`sequence 35`) para a sub-rede `10.0.40.0/24` acima do `permit ip any any` (`sequence 40`):

```text
sw1#conf t
sw1(config)#ip access-list extended GUEST-IN
sw1(config-ext-nacl)#35 deny ip any 10.0.40.0 0.0.0.255
```

---

## 🔄 Comparativo: Antes vs. Depois da ACL `GUEST-IN` (Mermaid)

```mermaid
sequenceDiagram
    participant G1 as guest1 (10.0.20.11)
    participant SW as sw1 (SVI Vlan20 / GUEST-IN)
    participant PRN as prn1 (10.0.40.10)
    participant SRV as srv1 (10.0.30.10)

    Note over G1,PRN: ANTES da regra 35 na GUEST-IN
    G1->>SW: ICMP Echo Request -> 10.0.40.10
    SW->>PRN: Encaminhado (permit ip any any)
    PRN-->>G1: Reply from 10.0.40.10 (0% loss)

    Note over G1,PRN: DEPOIS da regra 35 (deny ip any 10.0.40.0/24)
    G1->>SW: ICMP Echo Request -> 10.0.40.10
    SW--xG1: Reply from 10.0.20.1: Destination host unreachable (100% loss)

    Note over G1,SRV: Acesso HTTP permitido mantido (guest2 -> srv1)
    G1->>SW: HTTP HEAD -> 10.0.30.10:80
    SW->>SRV: Permitido (regra 10)
    SRV-->>G1: HTTP/1.1 200 OK (nginx/1.24.0)
```

---

## ✅ Validação Final

* **Antes da ACL (ping para `10.0.40.10` a partir do Windows):**
  ```text
  C:\Users\Administrator>ping 10.0.40.10
  Reply from 10.0.40.10: bytes=32 time=1ms TTL=127
  Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)
  ```

* **Depois da ACL `GUEST-IN` (bloqueio confirmado para `guest1`):**
  ```text
  C:\Users\Administrator>ping 10.0.40.10
  Reply from 10.0.20.1: Destination host unreachable.
  Packets: Sent = 4, Received = 0, Lost = 4 (100% loss)
  ```

* **Acesso ao servidor web `srv1` mantido para `guest2`:**
  ```text
  student@guest2:~$ curl -I 10.0.30.10
  HTTP/1.1 200 OK
  Server: nginx/1.24.0
  Date: Wed, 30 Dec 2026 00:10:23 GMT
  Content-Type: text/html
  Content-Length: 162
  Connection: keep-alive
  ETag: "158a3283-a2"
  Accept-Ranges: bytes
  ```

> **Nota:** Lembre-se de executar `copy running-config startup-config` (ou `write memory`) no `sw1` para salvar as alterações na NVRAM.