# Portfólio de Cibersegurança — Incident Reports & Threat Analysis

> Repositório de estudo e portfólio profissional, documentando projetos práticos de segurança defensiva (blue team), análise de ameaças e simulações de ataque em ambiente controlado.

---

##  Projetos neste repositório

###  SOC Home Lab — Detecção e Resposta a Incidentes com Wazuh
Laboratório prático completo simulando o ciclo real de um SOC: **atacar → detectar → investigar → documentar**. Um ambiente com 3 máquinas virtuais (SIEM, vítima e atacante) foi montado do zero, e 4 cenários de ataque distintos foram simulados e capturados em tempo real pelo Wazuh (SIEM open-source).

- SIEM (Wazuh) monitorando uma máquina Windows via agent
- Simulação de força bruta (RDP), reconhecimento de rede (port scan), execução suspeita via PowerShell e persistência via tarefa agendada
- Evidências reais capturadas: IPs, timestamps, linha de comando completa, IDs de evento do Windows
- Regra de detecção customizada criada no Wazuh
- Mapeamento de cada técnica ao MITRE ATT&CK
- Análise honesta de uma limitação real encontrada (cobertura HIDS vs. NIDS)

 [**Ver relatório completo**](soc-homelab-wazuh/incident-report.md)

---

###  Investigação de Phishing
Análise de cenário de phishing com identificação de indicadores de comprometimento (IOCs) e mapeamento ao MITRE ATT&CK.

 [Ver investigação](phishing-investigation-01.md)

---

###  MITRE ATT&CK — Playbook de Detecção e Mitigação *(em construção)*
Projeto planejado: para cada técnica, cobrir três perspectivas — como o atacante usa (red team), como detectar (threat hunting) e como mitigar (blue team / GRC). O objetivo é construir uma base sólida de raciocínio sobre como um atacante pensa, o rastro que isso deixa no ambiente, e o que efetivamente reduz o risco — complementando a prática do Home Lab acima com uma referência conceitual própria, escrita com minhas palavras (não uma cópia do site do MITRE).

*Em breve neste repositório.*

---

##  Próximos passos do portfólio

- Implementar um NIDS (Suricata) no Home Lab para cobrir a lacuna de detecção de tráfego de rede identificada durante os testes
- Criar regras de correlação no Wazuh para detecção proativa de força bruta
- Testar cenários adicionais usando o framework [Atomic Red Team](https://github.com/redcanaryco/atomic-red-team)
- Publicar o Playbook MITRE ATT&CK (8 técnicas já estudadas, cobrindo do acesso inicial ao impacto)

##  Referências gerais

- [MITRE ATT&CK](https://attack.mitre.org)
- [Atomic Red Team](https://github.com/redcanaryco/atomic-red-team)
- [Wazuh Documentation](https://documentation.wazuh.com)
- [Sysinternals Suite](https://learn.microsoft.com/sysinternals)
- [LOLBAS Project](https://lolbas-project.github.io)

## ⚠️ Aviso

Conteúdo com fins educacionais e de portfólio profissional. Todos os testes de ataque foram realizados em ambiente de laboratório isolado (máquinas virtuais em rede interna), sem qualquer exposição externa ou uso contra sistemas reais. Este repositório documenta comportamento de adversários em nível conceitual e prático controlado, e não contém exploits funcionais, malware ou instruções operacionais de ataque para uso indevido.
Atualiza README com projeto SOC Home Lab
