# Incident Report — SOC Home Lab: Simulação de Ataques e Detecção com Wazuh

**Autor:** João Victor Brito
**Data do laboratório:** 19–21 de julho de 2026
**Ambiente:** Lab isolado (VirtualBox, rede NAT interna, sem exposição externa)

---

## Sumário Executivo

Este relatório documenta uma simulação completa de ataque e detecção realizada em um ambiente de laboratório controlado, com o objetivo de praticar o ciclo real de um SOC (Security Operations Center): **atacar → detectar → investigar → documentar → recomendar**.

Foram simulados 4 cenários de ataque distintos contra uma máquina Windows 11, usando o Kali Linux como origem, com o Wazuh (SIEM open-source) monitorando e registrando os eventos em tempo real. Dos 4 cenários, **3 geraram evidências de detecção completas e ricas em detalhes**, e **1 revelou uma limitação real e importante da arquitetura de monitoramento usada** — o que, na prática, é tão valioso quanto uma detecção bem-sucedida, porque mostra os limites reais de uma ferramenta baseada apenas em host (HIDS).

---

## Ambiente do Laboratório

| Componente | Papel | Detalhes técnicos |
|---|---|---|
| **wazuh-server** | SIEM (Manager + Indexer + Dashboard) | Ubuntu 26.04 LTS, IP `10.0.2.3`, Wazuh v4.9.2 |
| **windows-vitima** | Alvo / vítima | Windows 11 Enterprise LTSC, IP `10.0.2.4`, com Wazuh Agent instalado |
| **kali-atacante** | Origem do ataque | Kali Linux 2026.2, IP `10.0.2.5` |

Todas as máquinas estavam na mesma rede NAT interna (`10.0.2.0/24`), isolada do restante da internet — nenhum ataque real ou tráfego externo foi exposto durante os testes.

![Dashboard geral do Wazuh](screenshots/01-wazuh-dashboard-overview.png)
*Visão geral do Wazuh Dashboard, mostrando alertas por severidade nas últimas 24 horas.*

![Agent conectado e ativo](screenshots/02-agent-conectado.png)
*Agent `windows-vitima` registrado e com status Active no Wazuh, confirmando a comunicação entre a máquina vítima e o Manager.*

---

## Cenário 1 — Força Bruta contra RDP (Brute Force)

### O que é essa técnica, em termos simples
Força bruta é basicamente "tentar adivinhar a senha certa testando muitas opções, uma atrás da outra, até acertar". É uma das formas mais antigas e ainda mais comuns de invasão — porque, surpreendentemente, ainda funciona: muita gente (e muita empresa) usa senhas fracas ou reaproveitadas.

Nesse teste, simulei um atacante tentando adivinhar a senha de um usuário legítimo (`joao`) para acessar a máquina Windows via **RDP** (Remote Desktop Protocol — o protocolo que permite controlar um computador remotamente, muito usado em empresas para acesso a servidores e estações de trabalho).

### Como o ataque foi feito
Usei a ferramenta **Hydra** (uma das mais conhecidas para esse tipo de teste) a partir do Kali, apontando para a porta 3389 (RDP) da máquina Windows, testando senhas de uma wordlist real de senhas vazadas (o famoso `rockyou.txt`, usado universalmente em testes de segurança).

```bash
hydra -l joao -P /usr/share/wordlists/rockyou.txt -t 1 -W 5 rdp://10.0.2.4
```

### O que aconteceu na prática (e os obstáculos reais que encontrei)
Essa etapa não foi nada trivial, e isso é parte importante do aprendizado:

1. **Primeira tentativa falhou** — o módulo RDP do Hydra é instável (a própria ferramenta avisa que é "experimental"), e a conexão simplesmente não se estabelecia.
2. Descobri que o Windows moderno usa **NLA (Network Level Authentication)**, uma camada de segurança extra no RDP que o Hydra não conseguia negociar. Precisei desabilitar temporariamente o NLA na VM vítima para o teste prosseguir — uma configuração que, em um ambiente real, **jamais deveria ser desabilitada**, e por isso vale a pena documentar como ponto de atenção.
3. Mesmo depois disso, o ataque continuava falhando de forma intermitente. Investigando mais a fundo, percebi que o **Windows já vem, por padrão, com uma política de bloqueio de conta (Account Lockout Policy)**: após 10 tentativas de login erradas em 10 minutos, a conta é bloqueada por 10 minutos. Essa é uma defesa nativa e eficaz contra exatamente esse tipo de ataque — e o fato de eu ter precisado *desativá-la* para o teste prosseguir é, por si só, uma prova de que ela funciona.
4. Depois de desativar o lockout (`net accounts /lockoutthreshold:0`), o ataque conseguiu rodar sem interrupções.

### Resultado do ataque
```
[3389][rdp] host: 10.0.2.4   login: joao   password: password123
1 of 1 target successfully completed, 1 valid password found
```

A senha `password123` foi descoberta com sucesso — ela estava na posição 1.384 da wordlist rockyou.txt, o que na prática significa que, mesmo sendo uma senha "razoavelmente comum" e não a mais óbvia de todas, ainda assim foi encontrada em poucos minutos.

### O que o Wazuh detectou
O SIEM capturou **centenas de eventos de tentativa de login falha** (Windows Event ID **4625**) durante o ataque, seguidos por um evento de **login bem-sucedido** (Event ID **4624**) no momento exato em que a senha certa foi testada.

**Evento de falha (exemplo, repetido centenas de vezes):**
```
Timestamp: 2026-07-19 13:20:18.218
Event ID: 4625
IP de origem: 10.0.2.5 (kali)
Hostname de origem: kali
Usuário alvo: joao
Motivo da falha: %%2313 (nome de usuário ou senha incorretos)
Tipo de logon: 3 (Network)
Pacote de autenticação: NTLM
```

**Evento de sucesso:**
```
Timestamp: 2026-07-19 13:20:16.006
Event ID: 4624
Mensagem: "Uma conta foi acessada com sucesso."
Usuário: joao
Domínio: WINDOWS-VITIMA
IP de origem: 10.0.2.5
Hostname de origem: kali
ID de Logon: 0x16970F5
SID da conta: S-1-5-21-1788855093-3817701937-3831131008-1000
Pacote de autenticação: NTLM v2
```

> **Observação técnica interessante:** o tipo de logon registrado foi **3 (Network)**, não **10 (RemoteInteractive)**, que seria o esperado para uma sessão RDP completa com interface gráfica. Isso acontece porque o Hydra autentica via protocolo de rede (NTLM) sem chegar a estabelecer a sessão gráfica completa do RDP — uma diferença sutil, mas importante para quem for analisar esse tipo de log no dia a dia: um ataque de força bruta via ferramenta automatizada pode "parecer" diferente de um acesso remoto manual feito por uma pessoa.

![Resultado do Hydra no terminal](screenshots/05-hydra-resultado-sucesso.png)
*Terminal do Kali mostrando o Hydra encontrando a senha correta após a simulação de força bruta.*

![Eventos de falha de logon (4625)](screenshots/03-brute-force-falhas-4625.png)
*Wazuh Discover mostrando múltiplos eventos de falha de logon (Event ID 4625), gerados pelas tentativas de senha incorretas.*

![Evento de sucesso de logon (4624)](screenshots/04-brute-force-sucesso-4624.png)
*Detalhe do evento de logon bem-sucedido (Event ID 4624), confirmando a conta comprometida, IP de origem e horário exato.*

### Indicadores de Comprometimento (IOCs)

| Tipo | Valor |
|---|---|
| IP do atacante | 10.0.2.5 |
| Hostname do atacante | kali |
| Usuário-alvo comprometido | joao |
| Senha comprometida | password123 |
| Ferramenta identificada | Hydra v9.7 |
| Porta/serviço alvo | 3389/tcp (RDP) |

### Mapeamento MITRE ATT&CK
- **T1110** — Brute Force
- **T1110.001** — Password Guessing

### Recomendações de mitigação
1. **Manter o NLA (Network Level Authentication) sempre ativado** — é uma barreira real contra ferramentas automatizadas de ataque.
2. **Manter a política de bloqueio de conta ativa** (o padrão do Windows já ajuda bastante, mas pode ser reforçado).
3. **Usar autenticação multifator (MFA)** para acesso remoto — mesmo que a senha seja descoberta, o acesso ainda seria bloqueado.
4. **Não expor RDP diretamente à internet** — usar VPN como camada intermediária é a prática recomendada em qualquer ambiente corporativo.
5. **Monitorar e alertar automaticamente** sobre múltiplas falhas de logon em curto intervalo de tempo (uma regra de correlação no Wazuh poderia gerar um alerta de alta severidade nesse padrão).

---

## Cenário 2 — Reconhecimento de Rede (Port Scan com Nmap)

### O que é essa técnica, em termos simples
Antes de atacar qualquer coisa, um invasor de verdade quase sempre faz primeiro um "reconhecimento" — como um ladrão que dá uma volta no quarteirão pra ver quais portas e janelas estão abertas antes de tentar entrar. Na cibersegurança, isso se chama **port scanning**: uma varredura que descobre quais portas (serviços) estão abertas em uma máquina, e às vezes até qual sistema operacional ela roda.

### Como o teste foi feito
```bash
nmap -sV -A 10.0.2.4
```
Esse comando faz uma varredura completa: detecta portas abertas, tenta identificar a versão dos serviços rodando, e tenta até adivinhar o sistema operacional (OS fingerprinting).

### Resultado do scan
```
PORT     STATE SERVICE       VERSION
3389/tcp open  ms-wbt-server Microsoft Terminal Services

Informações reveladas sem qualquer autenticação:
- Nome do computador: WINDOWS-VITIMA
- Sistema operacional: Windows 10/11
- Detalhes do certificado SSL/TLS usado no RDP
```

Isso já mostra algo importante: mesmo sem conseguir entrar em lugar nenhum, um atacante consegue coletar informação valiosa só observando de fora — o nome da máquina, o sistema operacional, e a porta de acesso remoto disponível. Essa informação sozinha já ajuda a planejar o próximo passo de um ataque real (como foi o Cenário 1).

![Resultado do scan Nmap](screenshots/06-nmap-scan-resultado.png)
*Saída completa do Nmap, revelando a porta RDP aberta, o hostname da máquina e detalhes do certificado SSL/TLS, sem qualquer autenticação.*

### O achado mais importante deste cenário — uma limitação real do SIEM
Ao buscar no Wazuh por qualquer evento relacionado a esse scan, **nenhum log foi encontrado**. Refiz o teste duas vezes, em horários diferentes, e busquei de várias formas (por texto livre, por IP de origem, por janela de tempo específica) — em nenhuma delas apareceu qualquer evento correlacionável ao port scan.

Isso não é uma falha da configuração — é uma **limitação estrutural e esperada**: o Wazuh, no formato em que está configurado neste lab, é um **HIDS (Host-based Intrusion Detection System)** — ele monitora o que acontece *dentro* do sistema operacional (logs de eventos do Windows: logons, criação de processos, alterações de arquivo, etc.). Um port scan, por sua natureza, não gera nenhum evento *dentro* do Windows — ele é só uma sequência de pacotes de rede testando portas, sem nunca autenticar ou executar nada no host.

Para detectar esse tipo de atividade, seria necessário um **NIDS (Network-based Intrusion Detection System)**, como Suricata ou Snort, monitorando o tráfego de rede diretamente (na camada de rede, não no sistema operacional). Isso é um "buraco" real de cobertura em qualquer SOC que dependa só de HIDS — e reconhecer esse tipo de limitação é justamente o tipo de raciocínio maduro que se espera de quem trabalha com segurança de verdade.

### Indicadores de Comprometimento (IOCs)

| Tipo | Valor |
|---|---|
| IP do atacante | 10.0.2.5 |
| Ferramenta identificada | Nmap 7.99 |
| Informação exposta | Nome do host, SO, certificado RDP |

### Mapeamento MITRE ATT&CK
- **T1595** — Active Scanning
- **T1046** — Network Service Discovery

### Recomendações de mitigação
1. **Implementar um NIDS complementar** (Suricata/Snort) para cobrir a lacuna de detecção de tráfego de rede que o HIDS sozinho não cobre.
2. **Configurar firewall com detecção de scan** (muitos firewalls corporativos já detectam e bloqueiam padrões de varredura de porta automaticamente).
3. **Reduzir a superfície de ataque**, expondo apenas os serviços estritamente necessários.
4. **Usar honeypots** em portas não utilizadas para detectar reconhecimento de rede de forma proativa (um invasor que "bate" numa porta-isca já denuncia sua presença).

---

## Cenário 3 — Execução Suspeita via PowerShell

### O que é essa técnica, em termos simples
Boa parte do malware moderno não chega como um "arquivo .exe suspeito" clássico — ele chega como um **comando**, executado através de ferramentas legítimas do próprio sistema operacional (uma técnica chamada *"living off the land"*, ou "viver da terra": usar as próprias ferramentas do sistema para fins maliciosos, o que dificulta a detecção porque tecnicamente nada de "estranho" foi instalado). O PowerShell é uma das ferramentas mais usadas para isso, porque é extremamente poderoso e vem instalado por padrão em todo Windows.

Um padrão clássico e muito usado por malware real é: baixar um script de algum servidor remoto e executá-lo diretamente na memória, sem nunca salvar nada em disco — dificultando ainda mais a detecção por antivírus tradicionais.

### Como o teste foi feito
Na primeira tentativa, tentei simular esse padrão completo:
```powershell
powershell.exe -nop -w hidden -c "IEX (New-Object Net.WebClient).DownloadString('...')"
```

**O Windows Defender bloqueou essa tentativa imediatamente** — o que, por si só, já é uma informação valiosa: esse padrão de comando (flags de execução oculta + download e execução direta) é uma assinatura tão conhecida de malware que o antivírus nativo do Windows já reconhece e bloqueia de cara, antes mesmo de qualquer SIEM entrar em ação.

Para poder observar o comportamento sem o bloqueio do antivírus interferir, simplifiquei o comando para manter o *padrão* de execução suspeita (flags de linha de comando incomuns), mas sem de fato baixar ou executar nada malicioso:
```powershell
powershell.exe -nop -c "Write-Host 'Simulacao de execucao suspeita'"
```

### Um obstáculo técnico que também virou aprendizado
Por padrão, o Windows registra que um processo foi criado (Event ID 4688), mas **não registra a linha de comando completa usada** — a menos que uma política específica de auditoria esteja habilitada. Sem essa configuração, o Wazuh via *que* o PowerShell rodou, mas não *o quê* exatamente foi executado — o que reduziria bastante o valor de qualquer investigação real.

Habilitei essa auditoria manualmente:
```powershell
auditpol /set /subcategory:"Criação de Processo" /success:enable
New-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System\Audit" -Name "ProcessCreationIncludeCmdLine_Enabled" -Value 1 -PropertyType DWord -Force
```

Depois dessa mudança, o log passou a capturar a linha de comando completa, algo essencial para qualquer investigação de segurança séria.

### O que o Wazuh detectou (depois do ajuste de auditoria)
```
Timestamp: 2026-07-21 17:15:10.380
Event ID: 4688
Processo pai: C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe
Novo processo: C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe
Linha de comando completa: "C:\WINDOWS\System32\WindowsPowerShell\v1.0\powershell.exe" -nop -c "Write-Host 'Simulacao de execucao suspeita'"
Usuário: joao
Domínio: WINDOWS-VITIMA
```

![Evento de PowerShell suspeito detectado](screenshots/07-powershell-suspeito-4688.png)
*Detalhe do evento 4688 mostrando a linha de comando completa capturada após habilitar a auditoria de linha de comando.*

### Indicadores de Comprometimento (IOCs)

| Tipo | Valor |
|---|---|
| Processo | powershell.exe |
| Flags suspeitas | `-nop`, `-w hidden` (na tentativa original bloqueada pelo Defender) |
| Usuário que executou | joao |

### Mapeamento MITRE ATT&CK
- **T1059.001** — Command and Scripting Interpreter: PowerShell
- **T1105** — Ingress Tool Transfer (na tentativa original, envolvendo download)

### Regra de detecção customizada criada no Wazuh
Como parte do projeto, foi criada uma regra customizada em `/var/ossec/etc/rules/local_rules.xml` para detectar automaticamente esse padrão de comportamento:

```xml
<group name="local,powershell_suspicious,">
  <rule id="100100" level="12">
    <if_group>windows</if_group>
    <field name="win.eventdata.commandLine" type="pcre2">(?i)downloadstring|iex|-enc |hidden|-nop</field>
    <description>PowerShell suspeito: possível download/execução em memória</description>
    <mitre>
      <id>T1059.001</id>
      <id>T1105</id>
    </mitre>
  </rule>
</group>
```

### Recomendações de mitigação
1. **Manter o Windows Defender (ou EDR equivalente) sempre ativo e atualizado** — ele já demonstrou eficácia bloqueando o padrão mais agressivo.
2. **Habilitar auditoria de linha de comando em todo o ambiente corporativo** (não só no lab) — sem isso, boa parte do valor investigativo de um SIEM se perde.
3. **Implementar Constrained Language Mode ou PowerShell Script Block Logging**, que registra não só a linha de comando, mas o conteúdo completo de scripts executados.
4. **Restringir a execução de PowerShell** para usuários que realmente precisam dele (princípio do menor privilégio).

---

## Cenário 4 — Persistência via Tarefa Agendada

### O que é essa técnica, em termos simples
Depois que um atacante consegue acesso a uma máquina, o próximo objetivo geralmente é **garantir que ele não perca esse acesso** — mesmo que a máquina seja reiniciada, mesmo que o usuário faça logoff. Isso se chama "persistência". Uma das formas mais simples (e mais usadas na prática) é criar uma tarefa agendada que executa algo automaticamente sempre que o usuário faz login.

### Como o teste foi feito
```powershell
schtasks /create /sc onlogon /tn "UpdaterService2" /tr "C:\Windows\System32\calc.exe"
```
Esse comando cria uma tarefa chamada "UpdaterService2" (um nome propositalmente parecido com um serviço legítimo, técnica real usada por atacantes para passar despercebido) que executa a calculadora (`calc.exe`, usada aqui como *prova de conceito inofensiva* no lugar de um payload real) toda vez que alguém faz logon na máquina.

### Um obstáculo real (e uma boa lição sobre privilégios)
A primeira tentativa retornou **"Erro: acesso negado"** — criar tarefas agendadas exige privilégios de Administrador, mesmo para um usuário comum do sistema. Isso, na prática, é uma barreira de segurança funcionando: um atacante que só tenha conseguido acesso com um usuário comum (sem privilégios elevados) não conseguiria estabelecer esse tipo de persistência sem antes conseguir uma escalada de privilégio.

### O que o Wazuh detectou
```
Timestamp: 2026-07-21 17:15:25.613
Event ID: 4688
Processo pai: C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe
Novo processo: C:\Windows\System32\schtasks.exe
Linha de comando completa: "C:\WINDOWS\system32\schtasks.exe" /create /sc onlogon /tn UpdaterService2 /tr C:\Windows\System32\calc.exe
Usuário: joao
SID: S-1-5-21-1788855093-3817701937-3831131008-1000
```

![Evento de persistência via schtasks detectado](screenshots/08-persistencia-schtasks-4688.png)
*Detalhe do evento 4688 mostrando a criação da tarefa agendada "UpdaterService2" via schtasks.exe, com a linha de comando completa.*

### Indicadores de Comprometimento (IOCs)

| Tipo | Valor |
|---|---|
| Nome da tarefa criada | UpdaterService2 |
| Comando/payload associado | C:\Windows\System32\calc.exe |
| Gatilho | onlogon (executa a cada login) |
| Usuário que executou | joao |

### Mapeamento MITRE ATT&CK
- **T1053.005** — Scheduled Task/Job: Scheduled Task
- **T1547** — Boot or Logon Autostart Execution (categoria mais ampla)

### Recomendações de mitigação
1. **Monitorar a criação de novas tarefas agendadas** (Event ID 4698) como um sinal de alerta, especialmente para usuários não-administrativos.
2. **Aplicar o princípio do menor privilégio** rigorosamente — usuários comuns não deveriam ter permissão de criar tarefas agendadas de sistema.
3. **Auditar periodicamente tarefas agendadas existentes**, especialmente aquelas com nomes genéricos ou parecidos com serviços legítimos (`UpdaterService`, `SystemHelper`, etc. são nomes clássicos usados por malware real para se camuflar).
4. **Alertar automaticamente** sempre que uma tarefa agendada apontar para binários incomuns em locais como `System32` sendo executados por processos não relacionados a atualizações do sistema.

---

## Lições Aprendidas (Lessons Learned)

Esta seção reúne os aprendizados mais valiosos do projeto — muitos deles vieram justamente dos obstáculos e erros no meio do caminho, não só dos sucessos:

1. **Ferramentas de teste têm limitações reais.** O módulo RDP do Hydra é oficialmente "experimental", e isso se refletiu na prática com instabilidade de conexão. Aprendi a diagnosticar isso metodicamente (testando conectividade, ajustando parâmetros de threads, isolando variáveis) em vez de assumir erro de configuração.

2. **Defesas nativas do Windows funcionam de verdade.** Tanto o NLA quanto a política de bloqueio de conta interromperam ativamente os primeiros testes de força bruta — tive que desativá-los propositalmente para o teste prosseguir, o que é, na prática, a melhor prova possível de que funcionam.

3. **Um SIEM baseado em host (HIDS) tem limites estruturais.** O port scan não gerou nenhuma detecção, e isso não é bug — é a natureza da ferramenta. Um SOC maduro combina HIDS e NIDS para cobertura completa.

4. **Configuração padrão nem sempre é suficiente para investigação.** A ausência de auditoria de linha de comando por padrão no Windows quase me fez perder o dado mais importante de um dos ataques (o comando exato executado). Isso reforça a importância de hardening e configuração ativa de auditoria em qualquer ambiente real.

5. **Privilégio importa.** A tentativa de persistência falhou por falta de permissão administrativa — reforçando que, mesmo com uma conta comprometida, um atacante ainda enfrenta barreiras adicionais se o princípio do menor privilégio estiver bem aplicado.

---

## Próximos Passos para Evolução do Lab

- Implementar um NIDS (Suricata) para cobrir a lacuna de detecção identificada no Cenário 2.
- Criar regras de correlação no Wazuh para gerar alertas automáticos de alta severidade em casos de múltiplas falhas de logon em curto período (detecção proativa de força bruta).
- Testar cenários adicionais usando o framework **Atomic Red Team**, que permite simular técnicas MITRE ATT&CK de forma padronizada e repetível.
- Expandir a auditoria de linha de comando e Script Block Logging para todo o ambiente, não só a máquina de teste.

---

## Ferramentas Utilizadas

| Ferramenta | Função no projeto |
|---|---|
| VirtualBox | Virtualização das 3 máquinas do lab |
| Wazuh 4.9.2 | SIEM — coleta, correlação e visualização de eventos |
| Kali Linux 2026.2 | Sistema operacional de origem dos ataques |
| Hydra v9.7 | Ferramenta de força bruta |
| Nmap 7.99 | Ferramenta de reconhecimento de rede |
| Windows 11 Enterprise LTSC | Sistema-alvo (vítima) |
