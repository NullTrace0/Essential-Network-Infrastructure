# Módulo 4: Conceitos de STP – Spanning Tree Protocol

## Tópicos Abordados

### Propósito do STP

O Spanning Tree Protocol (STP) é essencial em redes de Camada 2 para evitar loops, que podem causar tempestades de broadcast e instabilidade. Quando existem links redundantes entre switches, o STP desativa seletivamente um ou mais caminhos para garantir uma topologia lógica sem loops.

### O Algoritmo Spanning Tree

- **Seleção do Root Bridge**: O switch com o menor Bridge ID (BID) torna-se o Root Bridge. O BID é composto pela prioridade do switch e seu endereço MAC.
- **Bloqueio de caminhos redundantes**: STP desativa links que poderiam causar loops, colocando portas no estado de bloqueio.
- **Recalcular em caso de falha**: Se a topologia muda (por exemplo, um link cai), o STP recalcula e converge para uma nova estrutura.

### Operações do STP

1. **Eleger o Root Bridge** – O menor BID vence.  
2. **Eleger as Root Ports** – Cada switch não-root escolhe a porta com menor custo até o Root.  
3. **Eleger as Designated Ports** – Em cada segmento, a porta mais próxima do Root torna-se Designated.  
4. **Eleger portas Alternadas (bloqueadas)** – Caminhos redundantes são bloqueados para evitar loops.

**Resumo dos papéis e estados das portas:**

| Papel da Porta | Estado     | Função                                   |
|----------------|------------|------------------------------------------|
| Root           | Forwarding | Melhor caminho até o Root Bridge         |
| Designated     | Forwarding | Melhor porta para um segmento            |
| Alternate      | Blocking   | Caminho redundante, mantido em standby   |

### Bridge ID (BID)

O Bridge ID é composto por:
- **Prioridade do switch** (padrão: 32768)  
- **Endereço MAC**  
- **Extended System ID** – Adiciona o ID da VLAN à prioridade (ex: 32768 + VLAN 1 = 32769)

Isso permite que o STP funcione de forma independente por VLAN.

### Per-VLAN Spanning Tree (PVST+)

O STP roda de forma independente por VLAN. Isso permite que cada VLAN tenha seu próprio Root Bridge e topologia lógica, otimizando o tráfego e permitindo balanceamento de carga.

### PortFast

O PortFast é usado em portas de acesso para ignorar os estados de escuta e aprendizado do STP. Isso permite que dispositivos como PCs e impressoras se conectem mais rapidamente. **Nunca** deve ser ativado em portas que possam conectar outros switches.

### BPDU Guard

O BPDU Guard desativa automaticamente uma porta com PortFast se receber um BPDU. Isso protege a rede contra loops acidentais causados por conexões incorretas.

> **Observação:** No Packet Tracer, os comandos relacionados ao BPDU Guard podem não funcionar corretamente. Foram incluídos nos labs com fins didáticos.

---

## Labs

Este módulo inclui cinco labs, cada um com configuração CLI, observações, e situações reais de simulação no Packet Tracer:

1. **Lab 1** – STP básico em ação (prevenção de loop)  
2. **Lab 2** – Eleição manual do Root Bridge  
3. **Lab 3** – Análise de papéis e estados das portas  
4. **Lab 4** – Testando PortFast e BPDU Guard  
5. **Lab 5** – PVST+ com Root Bridges diferentes por VLAN  

---

## Estrutura de Arquivos

/pt-files : Labs detalhados com observações
/img : Capturas de tela
/commands.txt : Comandos CLI de switches usados no módulo
README.md : Versão principal (em inglês)
README-fr.md : Versão em francês 

## Notas

Este módulo faz parte de um projeto pessoal de documentação com o objetivo de reforçar o conhecimento, registrar a jornada de aprendizado e servir como referência profissional. Todos os labs foram documentados com transparência — incluindo desafios e limitações encontradas durante a execução no Packet Tracer. – **NullTrace**