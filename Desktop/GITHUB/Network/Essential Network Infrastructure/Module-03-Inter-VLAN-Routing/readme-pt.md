# Módulo 3: Roteamento Inter-VLAN

## Tópicos Abordados

O Roteamento Inter-VLAN é o processo de encaminhar o tráfego de rede entre diferentes VLANs (Redes Locais Virtuais). Como as VLANs segmentam logicamente uma LAN em domínios de broadcast separados, dispositivos em VLANs diferentes não conseguem se comunicar diretamente na camada 2. Para habilitar essa comunicação, é necessário roteamento na camada 3.

Neste módulo, exploramos três tipos principais de roteamento Inter-VLAN:

- **Roteamento Inter-VLAN Legado:** Uso de múltiplas interfaces físicas do roteador, cada uma conectada a uma VLAN.
- **Router-on-a-Stick:** Uma única interface do roteador configurada com subinterfaces, cada uma marcada para uma VLAN via encapsulamento 802.1Q.
- **Switch de Camada 3 usando Interfaces Virtuais Comutadas (SVIs):** Uso de switch multilayer para rotear internamente entre VLANs.

Além disso, as diferenças entre switches de camada 2 e camada 3, e técnicas de troubleshooting para problemas de roteamento Inter-VLAN.


## Conceitos-Chave

### O que é um Gateway?

Um gateway é o endereço IP em um roteador ou dispositivo de camada 3 que atua como ponto de acesso ou saída para os dispositivos em uma VLAN se comunicarem fora do seu segmento de rede. Cada PC em uma VLAN usa o IP do gateway como rota padrão para alcançar outras VLANs ou redes externas.

### Por que PCs em VLANs Diferentes Conseguem se Pingar?

Normalmente, dispositivos em VLANs diferentes são isolados na camada 2 e não conseguem se comunicar diretamente. Porém, quando o roteamento Inter-VLAN está configurado — seja por roteador ou switch de camada 3 — o roteador encaminha o tráfego entre as VLANs, permitindo que PCs se comuniquem atravessando os limites das VLANs.


## Labs Realizados

### Lab 1: Roteamento Inter-VLAN Legado

**Objetivo:** Entender o roteamento entre VLANs usando interfaces físicas separadas no roteador.

**Resultado:** Roteamento entre VLAN 10 e VLAN 20 via interfaces físicas funcionou com sucesso.  
*Nota:* Pings iniciais falharam até atualização de tabelas ARP e rotas.


### Lab 2: Router-on-a-Stick

**Objetivo:** Configurar roteamento Inter-VLAN usando uma única interface do roteador com subinterfaces e encapsulamento 802.1Q.

**Resultado:** Roteamento entre VLANs sobre link trunk foi bem sucedido.  
*Nota:* O Packet Tracer não suporta o comando `switchport trunk encapsulation dot1q`, mas o trunk funcionou normalmente.


### Lab 3: Switch Camada 3 Usando SVIs

**Objetivo:** Configurar switch camada 3 com SVIs para roteamento Inter-VLAN sem roteador externo.

**Resultado:** Comunicação Inter-VLAN alcançada diretamente no switch com SVIs e roteamento IP ativado.


### Lab 4: Switch Camada 2 vs Camada 3

**Objetivo:** Comparar o comportamento dos switches de camada 2 e 3 quanto a VLANs e capacidade de roteamento.

**Resultado:**  
- Switch camada 2 manipulou VLANs, mas não roteou entre elas.  
- Switch camada 3 roteou com sucesso entre VLANs usando SVIs.


### Lab 5: Troubleshooting de Roteamento Inter-VLAN

**Objetivo:** Praticar diagnóstico e correção de problemas comuns em setups de roteamento Inter-VLAN com comandos de diagnóstico.

**Resultado:** Aplicação da metodologia de troubleshooting para verificar VLANs, trunk, subinterfaces do roteador e conectividade.


## Estrutura dos Arquivos

- `/pt-files`: Labs detalhados passo a passo com observações.  
- `/img`: Prints e imagens dos labs.  
- `/commands.txt`: Comandos CLI usados durante os labs.  
- `README-pt.md`, `README-fr.md`: Documentação localizada.


## Notas

Este módulo faz parte de um projeto pessoal de documentação, com objetivo de reforçar conhecimento, acompanhar o aprendizado e servir como referência profissional. Os labs são documentados com transparência, incluindo desafios e soluções encontrados durante os exercícios práticos no Packet Tracer. - *NullTrace*  
