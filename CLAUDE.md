# CLAUDE.md — Android Security Toolkit

Repositório de ferramentas OSINT e segurança para Termux no Android.
Desenvolvido e mantido por Vinicius (vbsestudos@gmail.com).

---

## Estrutura do projeto

```
bi/
├── android-security-toolkit/
│   ├── configs/
│   │   └── bashrc_additions.sh   # variáveis e aliases do ambiente Termux
│   ├── docs/
│   │   └── quick-reference.md    # referência rápida de comandos
│   ├── scripts/
│   │   ├── setup.sh              # instalação inicial (rodar uma vez)
│   │   ├── toolkit_menu.sh       # menu interativo dinâmico ← uso diário
│   │   ├── auto_recon.sh         # reconhecimento completo de domínio
│   │   ├── osint_person.sh       # OSINT de pessoa por username
│   │   ├── phone_osint.sh        # pipeline OSINT de número de telefone
│   │   ├── ip_lookup.sh          # geolocalização + WHOIS + portas de IP
│   │   ├── web_vuln_scan.sh      # scan de vulnerabilidades web
│   │   └── apk_analyze.sh        # análise estática de APK Android
│   └── README.md
├── CLAUDE.md                     ← este arquivo
└── docs/                         # outros documentos do repositório
```

---

## Ambiente de execução

- **Dispositivo:** Samsung com Termux (Android)
- **Arquitetura:** ARM64 / aarch64
- **Shell:** bash (`~/.bashrc` carrega `configs/bashrc_additions.sh`)
- **Segundo ambiente:** `proot-distro login ubuntu` — para ferramentas que precisam de glibc (wpscan, nikto completo)

### Variáveis de ambiente relevantes

| Variável | Valor padrão |
|----------|--------------|
| `$PREFIX` | `/data/data/com.termux/files/usr` |
| `$HOME` | `/data/data/com.termux/files/home` |
| `$TOOLS` | `$HOME/tools` |
| `$SCRIPTS` | `$HOME/scripts` |
| `$SECLISTS` | `$HOME/tools/SecLists` |

---

## Como usar (fluxo principal)

### Primeira vez (setup)

```bash
# 1. Clonar o repositório
cd ~ && git clone <repo> bi && cd bi

# 2. Instalar ferramentas
bash android-security-toolkit/scripts/setup.sh

# 3. Adicionar configurações ao shell
echo "source ~/bi/android-security-toolkit/configs/bashrc_additions.sh" >> ~/.bashrc
source ~/.bashrc

# 4. Configurar API key (opcional — para análise com IA)
echo 'export ANTHROPIC_API_KEY="sua-chave"' >> ~/.bashrc
```

### Uso diário

```bash
# Atualizar scripts
cd ~/bi && git pull

# Abrir menu interativo (detecta automaticamente o que está instalado)
bash ~/bi/android-security-toolkit/scripts/toolkit_menu.sh

# Atalho — adicionar uma vez ao ~/.bashrc:
alias menu="bash ~/bi/android-security-toolkit/scripts/toolkit_menu.sh"
```

---

## Ferramentas instaladas

### Telefone / OSINT de número

| Ferramenta | Instalação | Comando básico |
|-----------|------------|----------------|
| phoneinfoga | binário ARM64 em `$PREFIX/bin` | `phoneinfoga scan -n +5511...` |
| phoneintel | `pip install phoneintel` | `phoneintel --info +5511...` |
| phonenumbers | `pip install phonenumbers` | Python `import phonenumbers` |
| phone_osint.sh | script do repo | `bash .../phone_osint.sh +5511...` |

### Username / OSINT

| Ferramenta | Instalação | Comando básico |
|-----------|------------|----------------|
| sherlock | `pip install sherlock-project` | `\sherlock USERNAME --print-found` |
| h8mail | `pip install h8mail` | `h8mail -t email@exemplo.com` |

> **Alias conflict:** `~/.bashrc` tem `alias sherlock=...` apontando para caminho antigo.
> Usar `\sherlock` (com barra invertida) para ignorar o alias.

### Rede / IP

| Ferramenta | Instalação | Comando básico |
|-----------|------------|----------------|
| nmap | `pkg install nmap` | `nmap -T4 --top-ports 20 ALVO` |
| nexttrace | binário ARM64 em `$PREFIX/bin` | `nexttrace 8.8.8.8` |
| whois | `pkg install whois` | `whois dominio.com` |
| ip_lookup.sh | script do repo | `bash .../ip_lookup.sh 8.8.8.8` |

### Web

| Ferramenta | Instalação | Comando básico |
|-----------|------------|----------------|
| nikto | `pkg install nikto` | `nikto -h http://site.com` |
| sqlmap | `pkg install sqlmap` | `sqlmap -u "http://site.com?id=1" --dbs` |
| wpscan | Ubuntu proot (`gem install wpscan`) | `proot-distro login ubuntu` → `wpscan --url ...` |

### APK

| Ferramenta | Instalação | Comando básico |
|-----------|------------|----------------|
| apktool | `pkg install apktool` | `apktool d app.apk -o out/` |

---

## Scripts detalhados

### `toolkit_menu.sh` — menu principal

Detecta o que está instalado na inicialização e monta um menu numerado interativo. Pede o input necessário (número, username, IP, URL) e executa a ferramenta. Loop contínuo até escolher "Sair".

```bash
bash ~/bi/android-security-toolkit/scripts/toolkit_menu.sh
```

### `phone_osint.sh`

Pipeline: PhoneInfoga + numlookupapi.com.

```bash
bash ~/bi/android-security-toolkit/scripts/phone_osint.sh +5511999999999
```

### `ip_lookup.sh`

Geolocalização via ip-api.com + WHOIS + nmap top-20. Aceita IP ou domínio (resolve automaticamente).

```bash
bash ~/bi/android-security-toolkit/scripts/ip_lookup.sh 8.8.8.8
bash ~/bi/android-security-toolkit/scripts/ip_lookup.sh google.com
```

### `auto_recon.sh`

Reconhecimento de domínio: subfinder → httpx → emails → DNS → WHOIS → relatório IA (opcional).

```bash
bash ~/bi/android-security-toolkit/scripts/auto_recon.sh --no-ai alvo.com.br
```

### `osint_person.sh`

OSINT de pessoa: sherlock → theHarvester → DNS → relatório IA (opcional).

```bash
bash ~/bi/android-security-toolkit/scripts/osint_person.sh --no-ai USERNAME
```

### `web_vuln_scan.sh`

Scan web: nmap → nikto → sqlmap → relatório IA (opcional). Usar apenas em alvos autorizados.

```bash
bash ~/bi/android-security-toolkit/scripts/web_vuln_scan.sh --no-ai http://alvo.com
```

### `apk_analyze.sh`

Análise estática de APK: apktool → busca de secrets → permissões → relatório IA (opcional).

```bash
bash ~/bi/android-security-toolkit/scripts/apk_analyze.sh ~/Downloads/app.apk
```

---

## Problemas conhecidos

| Problema | Causa | Solução |
|---------|-------|---------|
| `\sherlock` falha com `No module named 'pandas'` | pandas não disponível via pkg no ARM | `pip install pandas --no-deps` ou criar mock |
| `theHarvester` não instalado corretamente | playwright 1.60.0 não existe para ARM | Usar via proot Ubuntu |
| `geoiplookup` não encontrado | pacote não disponível no Termux | Scripts usam ip-api.com via curl como alternativa |
| Fechar Termux não desinstala ferramentas | Ferramentas instaladas via `pkg`/`pip` persistem | Só reinstalar se reinstalar o Termux |

---

## Regras para Claude Code neste projeto

- Todos os scripts usam `--no-ai` para funcionar sem `ANTHROPIC_API_KEY`
- Binários para ARM64 são baixados diretamente de GitHub Releases (não compilados)
- `pip install` sempre com `--no-deps` quando houver conflito de dependências pesadas (pandas, playwright)
- Nunca ajudar com: rastrear localização de pessoas via link falso, descobrir IP de número WhatsApp, deanonimizar contas por cruzamento de contatos
- Manter o `toolkit_menu.sh` como ponto de entrada principal; atualizar quando novos scripts forem adicionados
- Branch de desenvolvimento: `claude/android-security-toolkit-1l43gw`

---

## Referências

- [Quick Reference](android-security-toolkit/docs/quick-reference.md) — comandos prontos por categoria
- [Artefato visual do toolkit](https://claude.ai/artifact/MJd7ktvgExRVvC2rU1wo2d) — menu online com botão copiar
