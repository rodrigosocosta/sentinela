# Sentinela

Ferramenta **open source**, **ultraleve** e **100% local** em **Rust** para auditoria de segurança e controle de rede no **Windows 10/11 (64-bit)**, operando discretamente na bandeja do sistema (*Tray*) com interface nativa sob demanda.

> **Documento completo de arquitetura, listas de bloqueio, orçamento de RAM e fases de entrega:** [ESCOPO.md](./ESCOPO.md)

---

## Princípios e Limites Técnicos

- **Limite rígido de memória:** **<= 100 MB de RAM** (meta operacional de ~20–35 MB minimizado na bandeja e ~45–75 MB com a janela aberta e listas carregadas).
- **Sem driver de kernel próprio e sem Npcap:** uso exclusivo de APIs nativas do Windows em *user-mode* (**WFP**, **ETW**, **IP Helper API**, **Event Log**, **WinTrust**).
- **Interface nativa leve:** bandeja + GUI nativa (`egui`/`eframe`), sem Electron nem WebView.
- **Zero telemetria:** nenhum dado sai do computador; listas abertas de bloqueio são baixadas apenas sob demanda do usuário.
- **Segurança operacional:** ações de bloqueio ou contenção exigem confirmação explícita, mantêm histórico reversível (*desfazer*) e protegem contra desativação da conta atual ou de serviços essenciais do Windows.

---

## Pilares do Projeto

1. **Rede, Saída de Dados e Controle via WFP**
   - Monitoramento de conexões TCP/UDP, consultas DNS e volume de tráfego por executável (**IP Helper API + ETW**), com caminho, assinatura digital e hash **SHA-256**.
   - Bloqueio por aplicativo via **WFP** (*Windows Filtering Platform*) sem driver de kernel.
   - Modo opcional **"Perguntar ao conectar"** para novos executáveis.
   - **Trava por hash SHA-256** para detectar alteração silenciosa de binários confiáveis.
   - **Auditoria de portas escutando (*Listening Ports*)**, destacando exposição externa vs. local.

2. **Bloqueador Leve de Anúncios (DNS) e Ameaças (IP)**
   - Bloqueio de anúncios e rastreadores via resolver/proxy **DNS local** ultraleve (`127.0.0.1:53`) com índice compacto em memória e liberação rápida.
   - Bloqueio de malware, C2 e botnets por **IP no WFP** com listas abertas baixadas em runtime (padrão recomendado: *HaGeZi Multi PRO mini* + *HaGeZi TIF IPs*).

3. **Auditoria de Contas e Backdoors**
   - Detecção de novas contas locais, ativações inesperadas, contas ocultas, alterações no grupo `Administradores`, **RDP** e chaves `authorized_keys` do OpenSSH.

4. **Persistência, Serviços e Integridade do Sistema**
   - Auditoria e vigilância contínua de Serviços do Windows, chaves de Registro (`Run`, `RunOnce`, `Winlogon`, `IFEO`), pasta Inicializar (`Startup`), Tarefas Agendadas e assinaturas **WMI**.
   - **Detector de processos disfarçados (*Masquerading*)** e cadeias pai→filho suspeitas.
   - **Guarda de exclusões do Windows Defender**.
   - **Vigia de alterações de rede do sistema** (`hosts`, Proxy e servidores DNS).

5. **Sentinela Anti-*Infostealer***
   - Alertas quando processos desconhecidos ou sem assinatura tentam acessar perfis de navegadores (cookies, senhas, tokens), `~/.ssh`, arquivos `.env` ou pastas de carteiras/credenciais.

6. **Baseline Local e Ações Reversíveis**
   - Baseline armazenado em **SQLite local**, destacando apenas novidades e anomalias com nível de risco (`Informativo`, `Atenção`, `Alto`) e explicações em português.

---

## Status do Projeto

- [x] Definição de escopo técnico, orçamento de RAM e pesquisa de listas abertas ([ESCOPO.md](./ESCOPO.md))
- [x] Inicialização do repositório open source
- [ ] **Fase 1 (MVP):** estrutura do workspace Rust, coleta de baseline, monitor ETW/IP Helper, controle WFP, bloqueador DNS/IP e interface nativa na bandeja
- [ ] **Fase 2:** detecções avançadas anti-*infostealer* e *masquerading*, assinatura digital open source e exportação de relatórios

---

## Licença

Distribuído sob a licença **MIT**. Consulte [LICENSE](./LICENSE) para mais detalhes.
