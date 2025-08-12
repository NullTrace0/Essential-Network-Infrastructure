# Módulo 05 – EtherChannel

## Tópicos Abordados

### Introdução ao EtherChannel
O EtherChannel é uma tecnologia de agregação de links que permite combinar vários links Ethernet físicos em um único link lógico. Essa técnica aumenta a largura de banda e fornece redundância entre os switches, melhorando a confiabilidade e a eficiência da rede. É amplamente utilizado em ambientes corporativos para evitar gargalos e pontos únicos de falha.

### EtherChannel Estático vs. Dinâmico
Existem duas categorias principais de EtherChannel:

- **EtherChannel Estático:** Configurado manualmente usando `mode on`. Não utiliza protocolos de negociação e requer atenção para evitar incompatibilidades.
- **EtherChannel Dinâmico:** Usa protocolos de negociação para formar o canal automaticamente:
  - **PAgP (Port Aggregation Protocol):** Protocolo proprietário da Cisco.
  - **LACP (Link Aggregation Control Protocol):** Protocolo padrão do setor, definido pelo IEEE 802.3ad.

### Modos LACP e PAgP
Compreender a compatibilidade entre os modos de negociação é essencial:

- **LACP:** Requer pelo menos um lado configurado como `active`.
- **PAgP:** Requer pelo menos um lado configurado como `desirable`.

Combinações como `auto + auto` (PAgP) ou `passive + passive` (LACP) não formarão o canal.

### Trunking com EtherChannel
O EtherChannel pode transportar múltiplas VLANs através de links agregados usando o modo **trunk**. Nesse cenário, a interface do `port-channel` deve ser configurada explicitamente, incluindo VLANs permitidas e VLAN nativa. O trunking assegura a comunicação consistente entre switches sem perder os benefícios da agregação de links.

### Problemas Comuns de Configuração
- Modos de EtherChannel incompatíveis (ex: um lado `on`, outro `active`)
- Incompatibilidades na VLAN nativa entre os switches
- Falta de configuração da interface lógica `port-channel`
- Portas de acesso mal configuradas para dispositivos finais

## Laboratórios Incluídos

| Lab # | Título | Conceitos-Chave |
|-------|--------|------------------|
| **Lab 1** | EtherChannel Estático | Configuração manual, sem negociação |
| **Lab 2** | EtherChannel com PAgP | Protocolo Cisco, compatibilidade de modos |
| **Lab 3** | EtherChannel com LACP | Protocolo IEEE, negociação dinâmica |
| **Lab 4** | EtherChannel com Trunking | Trunk de VLANs, VLAN nativa, configuração de `port-channel` |

Cada laboratório inclui um ambiente prático com Packet Tracer, exemplos de troubleshooting e principais aprendizados.

## Resultados Esperados

Ao final deste módulo, o aluno será capaz de:

- Compreender e configurar os diferentes modos de EtherChannel
- Diagnosticar e corrigir problemas comuns de configuração
- Configurar trunking sobre EtherChannel
- Utilizar ferramentas da CLI como `show etherchannel summary`, `show interfaces trunk` e `show spanning-tree`

## Ferramentas e Ambiente

- Cisco Packet Tracer (Simulação)
- Comandos Cisco IOS
- Configuração de switches e VLANs via CLI
- Testes de conectividade entre PCs (ex: `ping`)

## Notas

Este módulo faz parte de um projeto pessoal de documentação voltado ao reforço de conhecimento, rastreamento do aprendizado e criação de um material de referência profissional. Todos os laboratórios são documentados com transparência — incluindo desafios e limitações encontradas durante a execução no Packet Tracer. – NullTrace
