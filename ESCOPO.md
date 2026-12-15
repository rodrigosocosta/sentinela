# Sentinela — Escopo do Projeto

> **Nome provisório:** `sentinela` (pode ser alterado pelo usuário antes da primeira release)  
> **Licença sugerida:** MIT (projeto open source)  
> **Plataforma-alvo:** Windows 10/11 (64-bit)  
> **Linguagem:** Rust  

---

## 1. Objetivo

Criar uma ferramenta **open source**, **extremamente leve** e **100% local** em Rust para auditoria e proteção pessoal no Windows, rodando na bandeja do sistema (*Tray*) com janela nativa sob demanda (*GUI*, sem Electron/WebView).

A ferramenta foca em responder continuamente a quatro perguntas práticas:
1. **Algum programa está enviando dados que não deveria pela rede?**
2. **Existe alguma conta extra, permissão indevida ou acesso remoto (backdoor) no PC?**
3. **Algum serviço, tarefa ou executável suspeito foi adicionado na inicialização ou durante o uso?**
4. **Algum processo desconhecido está tentando ler dados sensíveis ou burlar proteções do Windows?**

---

## 2. Requisitos Não Funcionais (Obrigatórios)

- **Consumo máximo de memória RAM:** **<= 100 MB** (meta operacional: **~20–35 MB** minimizado na bandeja e **~45–75 MB** com a janela aberta e listas carregadas).
- **CPU em repouso:** **< 1–2%** na bandeja.
- **Sem driver de kernel próprio e sem Npcap:** usar exclusivamente APIs nativas do Windows (**WFP**, **ETW**, **IP Helper API**, **Event Log**, **WinTrust**) para máxima estabilidade, auditabilidade e simplicidade.
- **Zero telemetria e zero dependência de nuvem:** nenhum dado sai do PC sem ação explícita do usuário (ex.: atualizar listas abertas de bloqueio).
- **Segurança operacional:** toda ação destrutiva ou de bloqueio exige **confirmação explícita**, mantém histórico para **desfazer** e possui trava para nunca desativar a conta atual do usuário nem serviços essenciais do Windows.

### Orçamento de RAM estimado (teto: 100 MB)

| Componente | Estimativa de RAM | Estratégia para economizar memória |
| :--- | :---: | :--- |
| Bandeja (*Tray*) + GUI nativa (`egui`/`eframe`) | 10–30 MB | Destruir/pausar renderização da janela quando minimizada na bandeja |
| Motor de coleta (**ETW** + **IP Helper** + Event Log) | 10–15 MB | Buffers circulares limitados; agregação incremental em memória |
| Bloqueador DNS/IP local (listas compactadas) | 10–20 MB | Índice compacto (**FST** / radix trie ou hash de domínios wildcard) em vez de strings soltas |
| Banco local SQLite (baseline, alertas, desfazer) | 5–10 MB | Cache pequeno (`PRAGMA cache_size`), retenção configurável de histórico |
| Gerenciador **WFP** + regras + hash cache | 3–8 MB | Cache LRU de hashes SHA-256 por `(caminho, tamanho, mtime)` |
| **Total estimado** | **38–83 MB** | **Folga segura abaixo do teto de 100 MB** |

---

## 3. Escopo Funcional

### 3.1. Rede, Saída de Dados e Controle via WFP
- **Monitoramento nativo (sem Npcap):** combinação de **IP Helper API** + **ETW** para atribuir conexões TCP/UDP, consultas DNS e volume de bytes enviados/recebidos ao executável exato (caminho, assinatura digital e **SHA-256**).
- **Bloqueio por aplicativo via WFP (*Windows Filtering Platform*):** criar e remover filtros nativos do Windows sem driver de kernel (modelo de referência: `simplewall`).
- **Modo "Perguntar ao conectar" (opcional):** quando um `.exe` novo (fora do baseline) tenta acessar a rede pela primeira vez, exibir aviso discreto com opções: **Permitir sempre**, **Permitir só desta vez** ou **Bloquear**.
- **Trava por hash SHA-256:** registrar o hash de cada programa liberado; se o binário mudar silenciosamente no disco (atualização inesperada ou substituição por malware), suspender a confiança e alertar o usuário antes de liberar novamente.
- **Auditoria de portas escutando (*Listening Ports*):** listar processos aguardando conexões de entrada, destacando exposição externa (`0.0.0.0` / `::`) vs. local (`127.0.0.1`).

### 3.2. Bloqueador de Anúncios (DNS) e Ameaças (IP)
- **Separação técnica correta:**
  - **Anúncios e rastreadores -> bloqueio por DNS** (via resolver/proxy DNS local ultraleve em Rust em `127.0.0.1:53` com suporte a wildcard de subdomínio e lista de liberação em 1 clique). Evita quebrar sites legítimos que compartilham IP em CDNs (Cloudflare, Akamai, AWS, Google).
  - **Malware / C2 / botnets -> bloqueio por IP no WFP** usando listas dedicadas de IPs maliciosos, além de regras manuais de IP/CIDR.
- **Listas abertas verificadas (pesquisadas via Firecrawl):**
  - **Padrão recomendado (equilíbrio proteção × RAM):**
    - [HaGeZi Multi PRO mini](https://cdn.jsdelivr.net/gh/hagezi/dns-blocklists@latest/wildcard/pro.mini-onlydomains.txt) (~123.791 domínios wildcard; projetada para bloqueadores com pouca RAM — GPL-3.0).
    - [HaGeZi Threat Intelligence Feeds (TIF) — IPs](https://cdn.jsdelivr.net/gh/hagezi/dns-blocklists@latest/ips/tif.txt) (IPv4 puro para firewall/WFP — GPL-3.0).
  - **Perfis opcionais configuráveis pelo usuário:**
    - Mais leve: [HaGeZi Multi LIGHT](https://cdn.jsdelivr.net/gh/hagezi/dns-blocklists@latest/wildcard/light-onlydomains.txt) (~91.409 domínios) ou [StevenBlack Unified Hosts](https://raw.githubusercontent.com/StevenBlack/hosts/master/hosts) (~90.754 entradas, adware + malware — MIT).
    - Intermediário / baixo falso positivo: [HaGeZi Multi NORMAL](https://cdn.jsdelivr.net/gh/hagezi/dns-blocklists@latest/wildcard/multi-onlydomains.txt) (~177.804 domínios) ou [OISD Big / Small](https://oisd.nl/setup).
    - Segurança extra (ameaças DNS e IPs): [HaGeZi TIF mini](https://cdn.jsdelivr.net/gh/hagezi/dns-blocklists@latest/wildcard/tif.mini-onlydomains.txt) (~126.882 domínios) e [IPsum](https://raw.githubusercontent.com/stamparm/ipsum/master/ipsum.txt) (Unlicense; usar nível `>= 3` para baixíssimo falso positivo).
  - *Nota de licenciamento:* as listas são **baixadas sob demanda pelo usuário** em runtime (não embutidas no código-fonte), mantendo o código do Sentinela sob licença MIT sem conflito com listas GPL-3.0.

### 3.3. Auditoria de Contas e Backdoors
- Inventário e alerta de alterações em contas locais do Windows (criação, ativação, contas ocultas).
- Monitoramento de membros do grupo `Administradores`.
- Verificação de **RDP** (Área de Trabalho Remota) e chaves autorizadas do OpenSSH (`authorized_keys`).

### 3.4. Persistência, Serviços e Integridade do Sistema
- **Pontos de inicialização:** Serviços do Windows, chaves de Registro (`Run`, `RunOnce`, `Winlogon`, `IFEO`), pasta Inicializar (`Startup`), Tarefas Agendadas e assinaturas **WMI** (*WMI Event Subscriptions*).
- **Vigia em tempo real:** alertas quando novos serviços, tarefas ou itens de inicialização surgem durante o uso.
- **Detector de processos disfarçados (*Masquerading*):** sinalizar binários que imitam nomes legítimos do Windows (`svchost.exe`, `lsass.exe`, `explorer.exe`, etc.) rodando de pasta inesperada ou sem assinatura válida da Microsoft, além de cadeias pai→filho suspeitas (ex.: navegador, PDF ou jogo lançando `powershell.exe` / `cmd.exe` oculto).
- **Guarda de exclusões do Windows Defender:** monitorar e alertar quando qualquer pasta, extensão ou executável for adicionado às exclusões do Windows Defender.
- **Vigia de alterações de rede do sistema:** alertar alterações inesperadas no arquivo `hosts`, configurações de Proxy do Windows e servidores DNS configurados (excluindo alterações feitas pelo próprio Sentinela).

### 3.5. Sentinela Anti-*Infostealer*
- Monitorar acessos suspeitos (processo desconhecido ou sem assinatura tentando ler arquivos sensíveis fora do fluxo normal):
  - Perfis de navegadores (Chrome, Edge, Brave, Firefox — cookies, logins, tokens).
  - Pasta `~/.ssh` (chaves privadas).
  - Arquivos `.env` e pastas comuns de carteiras/credenciais configuráveis pelo usuário.

### 3.6. Baseline, Alertas e Ações Manuais
- **Baseline inicial:** grava estado confiável em SQLite local e destaca apenas novidades, alterações ou anomalias com nível de risco (`Informativo`, `Atenção`, `Alto`) e explicação clara em português.
- **Ações manuais (com confirmação e log de desfazer):**
  - Encerrar processo.
  - Bloquear ou liberar aplicativo/IP via WFP.
  - Desativar serviço, tarefa agendada ou item de inicialização (sempre reversível).
  - Desativar conta local suspeita (com trava contra desativar conta atual).
  - Marcar item como confiável (caminho + hash SHA-256).

---

## 4. Divisão de Entrega Sugerida

### Fase 1 — MVP Funcional
1. Estrutura do repositório Rust, CI básico, arquitetura modular (core, coleta Windows, WFP, DNS, storage, GUI).
2. Coleta de baseline + auditoria de **Contas/Backdoors**, **Serviços/Startup/Tarefas**, **Portas Escutando**, **Exclusões do Defender** e **Rede do sistema (`hosts`/Proxy/DNS)**.
3. Monitor de conexões por processo (**IP Helper + ETW**) + trava por **SHA-256** + **WFP** (bloquear/permitir + modo opcional *Perguntar ao conectar*).
4. Bloqueador DNS local leve + bloqueio de IPs maliciosos no WFP com atualização manual/agendada das listas abertas.
5. Interface nativa leve (`egui`/`eframe`) + ícone na bandeja com medição explícita de RAM (meta `<= 100 MB`).

### Fase 2 — Detecções Avançadas e Polimento
1. **Sentinela anti-*infostealer*** refinada (redução de falsos positivos com lista de processos legítimos).
2. **Detector de *Masquerading*** e cadeias pai→filho suspeitas + assinaturas **WMI** avançadas.
3. Assinatura digital gratuita para open source via **SignPath Foundation** (reduzir avisos do SmartScreen).
4. Modo comparativo "Antes e Depois" e exportação de relatórios.

---

## 5. Limitações Conhecidas (Transparência)
- Por operar em *user-mode* sem driver de kernel próprio, protege contra a grande maioria das ameaças reais (*infostealers*, RATs, mineradores, persistência comum), mas não substitui proteção contra *rootkits* de kernel.
- Tráfego HTTPS permanece criptografado: o Sentinela mostra **quem conectou, para qual domínio/IP e quanto enviou**, não o conteúdo interno descriptografado.
- Requer execução elevada (**Administrador**) para sessões completas de ETW, WFP, consulta de exclusões do Defender e ações de contenção.

---

## 6. Referências Técnicas Estudadas
- [Rustinel](https://github.com/Karib0u/rustinel) — telemetria nativa em Rust no Windows via ETW + Event Log.
- [simplewall](https://github.com/henrypp/simplewall) — uso leve de WFP sem driver de kernel próprio.
- [HaGeZi DNS Blocklists](https://github.com/hagezi/dns-blocklists) — listas de DNS wildcard otimizadas para baixa RAM + TIF IPs.
- [IPsum](https://github.com/stamparm/ipsum) — agregador de IPs maliciosos por nível de confiança.
