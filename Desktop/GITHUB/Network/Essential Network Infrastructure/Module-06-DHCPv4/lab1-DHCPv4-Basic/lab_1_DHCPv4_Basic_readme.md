## Labs Performed

### Lab 1 – DHCPv4 com Roteador e 2 PCs

**Goal:**  
Configurar um servidor DHCPv4 em um roteador Cisco para atribuição automática de endereços IP a dois PCs em uma mesma rede.

**Setup:**  
- 1 Roteador Cisco (NullTrace_Router0)
- 1 Switch Cisco (NullTrace_Switch0)
- 2 PCs (PC1 e PC2)
- Conexões:
  - PC1 ↔ Switch (Fa0/1)
  - PC2 ↔ Switch (Fa0/2)
  - Switch (Gig0/1) ↔ Roteador (Gig0/0/1)
- Cabo direto utilizado entre todos os dispositivos.
- Interface `Gig0/0/1` configurada com IP `192.168.1.1/24`.

**What worked:**  
- DHCP configurado corretamente no roteador, com pool `LAN_POOL`.
- IPs atribuídos automaticamente aos PCs via DHCP.
- Comandos de verificação (`show ip dhcp binding`, `ipconfig`) funcionaram como esperado.
- Conectividade testada com `ping` entre PCs e roteador.

**What didn’t work:**  
- Conexão inicial entre roteador e switch falhou devido ao cabo estar conectado na **interface errada** (`Gig0/0/0`, sem IP e shutdown).
- Interface do roteador estava administrativamente down.
- Solução: corrigir porta e ativar com `no shutdown`.

## File estructure

├── pt-files/
│ └── lab1_dhcpv4.md # Descrição detalhada com passos, erros e soluções
├── img/
│ └── lab1_topology.png # Print da topologia no Packet Tracer
├── commands.txt