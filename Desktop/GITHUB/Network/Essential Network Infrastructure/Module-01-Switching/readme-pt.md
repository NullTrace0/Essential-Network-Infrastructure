# Módulo 1 – Conceitos de Switching

Este módulo explora os conceitos fundamentais de switching em redes de computadores. Também inclui experimentos de laboratório que foram executados e documentados com observações reais, incluindo o que funcionou, o que não funcionou e os motivos.

---

## Tópicos abordados

### Encaminhamento de quadros (Frame Forwarding)

Um switch encaminha quadros com base no endereço MAC de destino. Ele lê o cabeçalho do quadro e usa sua tabela MAC para decidir para qual porta encaminhar.

### Tabela de endereços MAC

Também chamada de tabela CAM, essa tabela interna registra qual endereço MAC está acessível por qual porta. É assim que o switch "aprende" o layout da rede ao longo do tempo.

### Métodos de encaminhamento

#### Store-and-Forward Switching

Este método lê o quadro completo antes de encaminhá-lo. Ele verifica erros de CRC, o que o torna mais confiável, porém um pouco mais lento.

#### Cut-Through Switching

Cut-through começa a encaminhar o quadro assim que o endereço de destino é lido. É mais rápido, mas pode encaminhar quadros corrompidos, já que ignora a verificação de erros.

### Domínios de Switching

#### Domínios de colisão

Cada porta de um switch representa seu próprio domínio de colisão, o que ajuda a eliminar colisões de tráfego. Em contraste, todos os dispositivos conectados a um hub compartilham um único domínio de colisão.

#### Domínios de broadcast

Mensagens de broadcast (por exemplo, solicitações ARP) são enviadas para todos os dispositivos no mesmo domínio de broadcast. Os switches encaminham essas mensagens, a menos que VLANs sejam usadas para segmentar a rede.

#### Redução de congestionamento na rede

Switches ajudam a reduzir o congestionamento ao encaminhar o tráfego apenas para onde ele precisa ir, em vez de inundar toda a rede (como os hubs).

---

## Experimentos realizados

### Lab 2 – Tráfego de Broadcast e Domínios

**Objetivo:** Observar como um switch trata tráfego de broadcast, usando ARP como exemplo.

**Ambiente:**  
- 2 PCs conectados a um único switch  
- IPs definidos manualmente  
- Modo de Simulação no Packet Tracer usado como alternativa ao Wireshark

**Funcionou:**  
- ARP Request e ARP Reply foram visualizados com sucesso no Modo de Simulação  
- Confirmado que o switch faz flooding do ARP request inicialmente  
- Verificado que o ARP reply foi unicast após o aprendizado MAC

**Limitações:**  
- Não foi possível usar Wireshark nos PCs do Packet Tracer (não suportado)  
	- O Modo de Simulação foi usado como alternativa e forneceu visibilidade suficiente

---

### Lab 3 – Store-and-Forward vs Cut-Through Switching

**Objetivo:** Entender a diferença de comportamento entre os métodos store-and-forward e cut-through

**Ambiente:**  
- PC1 → Switch1 → Switch2 → PC2  
- Modo de Simulação e pings cronometrados usados para observar o comportamento

**Funcionou:**  
- Simulado o switching store-and-forward usando o comportamento padrão do Packet Tracer  

**Limitações:**  
- Tentativa de observar atraso com pacotes grandes (`-l 1000`) falhou (comando não aceito)  
- Não foi possível alterar o modo do switch para cut-through (não suportado no Packet Tracer)  
- Não foi possível simular quadros com erro (o Packet Tracer reinicia os eventos ao desconectar cabos)

**Resultado:**  
O conceito foi compreendido e parcialmente demonstrado via simulação.  
O experimento ainda foi útil como comparação, mesmo com limitações.

---

### Lab 4 – Domínios de Colisão: Hubs vs Switches

**Objetivo:** Comparar o comportamento de hubs e switches em comunicação simultânea e visualizar domínios de colisão

**Ambiente:**  
- PC1 e PC2 conectados a um hub (versão A)  
- Mesma configuração repetida com um switch (versão B)  
- Modo de Simulação usado para monitorar o tráfego

**Funcionou:**  
- Confirmado que o hub reencaminha todo o tráfego para todas as portas  
- Verificado que o switch só faz flooding no primeiro ping e depois usa a tabela MAC para unicast  
- Demonstrado que o switch separa domínios de colisão por porta

**Limitações:**  
- O Packet Tracer não mostra colisões de forma explícita, mas o padrão de tráfego ainda ilustra claramente o comportamento

**Observação:**  
Mesmo que um dos PCs não estivesse configurado, o switch ainda realizou o flooding (como esperado), então o primeiro ping foi suficiente para demonstrar o conceito.

**Status:** Este experimento demonstrou o conceito com eficiência.

---

## Estrutura de arquivos

- `/lab`: Resumo dos experimentos realizados
- `/img`: Capturas de tela
- `/commands.txt`: Comandos CLI comuns relacionados a switches
- `README.md`, `README-fr.md`: Versões traduzidas

---

## Notas

Este módulo faz parte de um projeto pessoal de documentação, com o objetivo de reforçar o aprendizado, registrar conhecimento e servir como material de referência profissional. Todos os experimentos são documentados com transparência — incluindo os desafios e limitações encontrados durante a execução no Packet Tracer.  
\- NullTrace
