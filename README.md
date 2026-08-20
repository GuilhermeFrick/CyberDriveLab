# CyberDriveLab (CDL)

**Open-Source Automotive Cybersecurity Experimentation Framework**

CyberDriveLab é um **framework aberto** que integra ferramentas **open-source** para
**gerar tráfego SOME/IP com ataques rotulados** a partir do simulador de direção autônoma
**CARLA** e **avaliar sistemas de detecção de intrusão (IDS)** em redes intraveiculares
(Ethernet automotivo, AUTOSAR Adaptive). Não é uma ferramenta única: é um ambiente que
**compõe** simulador + middleware SOME/IP + injeção de ataques + monitor/IDS num pipeline
reprodutível e conteinerizado.

> Estende a abordagem do [yes-carla-can](https://github.com/luigiluz/yes-carla-can) (CAN /
> AUTOSAR Classic) para o **barramento Ethernet veicular / SOME/IP** (AUTOSAR Adaptive).

---

## Arquitetura

![Arquitetura do CyberDriveLab](docs/architecture.png)

O CDL opera em **cinco camadas** (hoje em **malha aberta**):

1. **Simulação** — o **CARLA** conduz o veículo *ego* (via Traffic Manager) e produz dados de
   sensores realistas.
2. **Tradução sensor → SOME/IP** — o `carla_client`/`bridge_sender` lê os sensores a cada *tick*
   e os publica como **serviços SOME/IP** (vSomeIP-compatível) sobre UDP multicast.
3. **Rede SOME/IP intraveicular** — cada ECU é um **nó conteinerizado com IP próprio**; um nó
   **atacante** (IP fora do conjunto benigno) injeta ataques no barramento vivo, com
   **ground truth por pacote**.
4. **Monitor passivo** — captura o tráfego (PCAP / *stream*) por porta espelhada/TAP.
5. **Detecção** — o **pipeline de IDS** (content_ext / XGBoost) classifica o tráfego e produz
   as métricas.

---

## Componentes

| Diretório / módulo | Papel |
|---|---|
| `carla_client.py`, `scripts/bridge_sender.py` | Lê sensores do CARLA e publica serviços SOME/IP |
| `someip_network/` | Parser/serializer SOME/IP, rede, serviços, bridge |
| `sensors/` | GNSS, IMU, LiDAR, radar, colisão, *lane invasion* |
| `attacks/` | Injeção de ataques: `dos.py`, `fuzzy.py`, `replay.py`, `spoof.py` |
| `scripts/ids_monitor.py` | Monitor passivo + captura de tráfego rotulado |
| `defense/ids_training/` | Treino do IDS (a substituir pelo pipeline congelado do artigo) |
| `gui/`, `hud.py` | Visualização (HUD pygame, LiDAR top-down, ADAS ground truth) |
| `docker/` | `docker-compose` multi-serviço (ECU, IDS, atacante) |

### Serviços SOME/IP (implementados)

| Service ID | Serviço | Frequência | Conteúdo |
|---|---|---|---|
| `0x1001` | VehicleDynamics | 20 Hz | velocidade, steering, throttle, brake, gear |
| `0x1002` | GNSS | 5 Hz | latitude, longitude, altitude, heading |
| `0x1003` | IMU | 20 Hz | aceleração e giroscópio 3D |
| `0x1004` | LiDAR | 10 Hz | nº de pontos, objeto mais próximo, lista de objetos |
| `0x1005` | AEB | 20 Hz | estado AEB, TTC, frenagem de emergência |

### Ataques

| Ataque | Descrição |
|---|---|
| **DoS** | Flood de notificações acima da frequência legítima |
| **Fuzzy** | Service ID / Method ID / payload aleatórios |
| **Replay** | Reenvio de pacotes capturados |
| **Spoof / MITM** | Injeção de dados de sensor/ADAS falsos (*suppress* / *inject*) |

---

## Como rodar (estado atual — malha aberta)

```bash
# 1. Iniciar o CARLA (host com GPU)
CarlaUE4.exe -quality-level=Low            # Windows
# ./CarlaUE4.sh -RenderOffScreen           # Linux headless

# 2. Subir a rede SOME/IP conteinerizada (ECU + monitor)
docker compose -f docker/docker-compose.yml up

# 3. Rodar a simulação (publica os serviços SOME/IP)
python carla_client.py

# 4. Injetar um ataque com ground truth
docker compose -f docker/docker-compose.yml --profile attack run attacker \
  python attacks/dos.py --rate 500 --duration 30
```

Detalhes de sensores, formato de pacote SOME/IP, HUD e a API do CARLA estão em
[`docs/IMPLEMENTATION-NOTES.md`](docs/IMPLEMENTATION-NOTES.md).

---

## Roadmap (o que precisamos fazer)

**Malha aberta — geração + avaliação (foco atual):**
- [x] CARLA + sensores + bridge SOME/IP (5 serviços) + HUD
- [x] Módulos de ataque (DoS, Fuzzy, Replay, Spoof) com injeção no barramento
- [x] Monitor passivo + Docker Compose multi-serviço
- [ ] **Rótulo de ataque** por pacote no `ids_monitor` (por IP de origem)
- [ ] **Coleta do dataset** (sessões normal + ataque) e conversão para PCAP/CSV
- [ ] **Integrar o IDS congelado** ([content_ext / XGBoost](https://github.com/GuilhermeFrick/someip-ids-multiclass-contentext))
      e rodar o **teste de transferência** (treina no baseline, avalia no tráfego do CDL):
  - [ ] **offline** — extrai PCAP → aplica pipeline congelado → macro-F1 / matriz de confusão
  - [ ] **online** — pipeline pacote a pacote no barramento vivo → taxa e latência de detecção

**Malha fechada — consequência física (trabalho futuro):**
- [ ] `someip_ros2_gateway` — SOME/IP → tópicos ROS2 para o **Autoware**
- [ ] `ros2_someip_gateway` — controle do Autoware → SOME/IP (0x1005 AEB)
- [ ] Subscriber no `carla_client` aplicando `VehicleControl` no CARLA
- [ ] Cenários com **consequência física verificável** (colisão / *phantom braking*)

---

## Contexto de pesquisa

O CDL é a segunda contribuição do artigo *"Detecção de Intrusão em Redes Intraveiculares
SOME/IP: um IDS Multiclasse Baseado em XGBoost e uma Ferramenta de Geração de Datasets"*.
O **IDS** avaliado é o detector multiclasse **content_ext / XGBoost**
([repositório](https://github.com/GuilhermeFrick/someip-ids-multiclass-contentext)); o CDL
gera tráfego de **outra origem** para medir a **generalização** desse detector.

## Referências

- **Kim et al. (2026)** — dataset SOME/IP público (baseline), figshare.
- **Luo et al. (2023)** — dataset de referência (PreScan + Simulink + Vector CANoe).
- **yes-carla-can** (SBRC 2026, UFPE) — CARLA + CAN bus, referência arquitetural.
