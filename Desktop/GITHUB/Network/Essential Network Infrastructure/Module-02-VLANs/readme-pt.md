# Módulo 2 – VLANs

## Tópicos Abordados

### VLAN (Rede Local Virtual)

Uma VLAN é uma segmentação lógica da rede, permitindo que dispositivos em diferentes localizações físicas se comuniquem como se estivessem na mesma rede local.

- **Segurança:** Isola dispositivos por domínios de broadcast. A comunicação entre VLANs exige um dispositivo de Camada 3.
- **Gerenciamento de Tráfego:** Reduz o tráfego de broadcast e melhora o desempenho da rede.
- **Facilidade de Administração:** Torna mais fácil agrupar dispositivos e aplicar políticas específicas.

### Tipos de VLAN
- **VLAN de Dados:** Usada para dispositivos de usuários finais (PCs, impressoras etc.)
- **VLAN de Voz:** Prioriza o tráfego de VoIP com suporte a QoS (Qualidade de Serviço)
- **VLAN de Gerenciamento:** Reservada para acesso administrativo a switches e outros dispositivos de rede

### Trunking de VLANs
Troncos (trunks) permitem que várias VLANs compartilhem um único link físico entre switches. Conceitos importantes:

- **Tagging 802.1Q:** Adiciona um ID de VLAN aos quadros Ethernet para manter o tráfego separado
- **VLAN Nativa:** Tráfego sem tag é atribuído automaticamente a essa VLAN
- **Problemas de Incompatibilidade:** VLANs nativas diferentes em cada ponta do trunk causam erros

### Domínios de Colisão
- **Hub:** Todos os dispositivos compartilham o mesmo domínio de colisão – mais colisões e perda de pacotes
- **Switch:** Cada porta é um domínio de colisão isolado – menos colisões, maior desempenho

---

## Labs Realizados

### Lab 1 – Configuração de VLANs em Switches  
**Objetivo:**  
Criar e atribuir VLANs em um único switch para isolar o tráfego entre dispositivos.

**Configuração:**  
- VLAN 10 (PC0) e VLAN 20 (PC1) configuradas no Switch 0  
- Portas atribuídas como acesso às respectivas VLANs  

**O que funcionou:**  
- Criação de VLANs e atribuição de portas realizada com sucesso  
- Dispositivos na mesma VLAN se comunicaram entre si via ping  

**O que não funcionou:**  
- Dispositivos em VLANs diferentes não se comunicaram (comportamento esperado sem roteamento)

**Conclusões:**  
- VLANs criam domínios de broadcast separados  
- Para haver comunicação entre VLANs é necessário um roteador ou switch de Camada 3  

---

### Lab 2 – Trunking e VLAN Nativa  
**Objetivo:**  
Permitir comunicação entre VLANs através de dois switches conectados por trunk.

**Configuração:**  
- Switch 0 e Switch 1 conectados via porta trunk  
- VLANs 10 e 20 criadas e atribuídas em ambos os switches  
- VLAN nativa definida como 99  
- PCs distribuídos entre as VLANs e os switches  

**O que funcionou:**  
- As VLANs foram transportadas com sucesso entre switches via trunk  
- Comando `show vlan brief` confirmou as VLANs ativas  
- Configuração da VLAN nativa com `switchport trunk native vlan 99` foi reconhecida corretamente

**O que não funcionou:**  
- Ping entre os PCs inicialmente falhou devido a configuração incorreta do trunk  
- Apareceu mensagem de **"Native VLAN mismatch"** quando os switches estavam com VLANs nativas diferentes  

**Conclusões:**  
- As VLANs nativas devem ser idênticas em ambos os lados do trunk  
- A VLAN 99 (nativa) não aparece no `show vlan brief`  
- Configuração de trunks é essencial para comunicação entre VLANs em switches diferentes  

---

### Lab 3 – Hub vs Switch: Domínios de Colisão  
**Objetivo:**  
Comparar como hub e switch tratam colisões e tráfego de rede.

**Configuração:**  
- Hub: Três PCs conectados, gerando tráfego simultâneo  
- Switch: Mesmos PCs conectados individualmente em portas diferentes  

**O que funcionou:**  
- Observação clara de colisões no cenário com hub  
- O switch isolou os domínios de colisão, evitando perda de pacotes  

**O que não funcionou:**  
- As capturas de tela do Packet Tracer não mostram colisões explicitamente  
- Explicações textuais foram mais eficazes que imagens neste caso  

**Conclusões:**  
- Hub opera na Camada 1 e compartilha o domínio de colisão entre todos os dispositivos  
- Switch opera na Camada 2 e atribui um domínio de colisão por porta  
- Switches oferecem melhor desempenho e menor risco de colisão  

---

## Estrutura de Arquivos

- `/pt-files`: Labs passo a passo com observações  
- `/img`: Capturas de tela e diagramas de rede  
- `/commands.txt`: Comandos comuns para configuração de VLANs e trunks  
- `README.md`, `README-fr.md`: Versões localizadas  

---

## Notas

Este módulo faz parte de um projeto pessoal de documentação com o objetivo de reforçar o conhecimento, acompanhar o progresso de aprendizagem e servir como material de referência profissional.  
Todos os labs são documentados de forma transparente, incluindo os desafios e limitações enfrentados durante a execução no Packet Tracer.  
— **NullTrace**
