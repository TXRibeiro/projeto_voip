# Checklist — Projeto VoIP (RCI / AGR 2025-2026)

**Como usar**: substitui `[ ]` por `[x]` quando completares cada tarefa. Usa qualquer editor de markdown (VS Code, Obsidian, GitHub) ou editor de texto simples.

---

## Fase 0 — Pré-requisitos e contexto

- [ ] Ler o enunciado completo (PDF) pelo menos 2x
- [ ] Ler a FAQ do projeto (TXT) — atenção às armadilhas comuns
- [ ] Confirmar qual é o menor nº de aluno do grupo → este é a extensão do IVR
- [ ] Distribuir tarefas entre membros do grupo
- [ ] Criar repositório Git partilhado para o projeto
- [ ] Ler capítulo de AGI no livro "Asterisk: The Definitive Guide" (ref [7]/[8]/[9])

**Decisões tomadas no início**:
- Extensão do IVR: `__________`
- Nº aluno menor do grupo: `__________`
- Linguagem dos AGI scripts: `Python / C / outro` (circular)

---

## Fase 1 — Setup do ambiente

### 1.1 Virtualização e SO
- [ ] VirtualBox instalado (versão recente)
- [ ] VM com Linux Mint 21 (ou Ubuntu equivalente) criada
- [ ] Placa de rede host-only adapter configurada (`vboxnet0` ou equivalente)
- [ ] Rede `192.168.56.0/24` confirmada (VM pega `192.168.56.101`)
- [ ] Ping host → VM funciona
- [ ] Ping VM → host funciona

### 1.2 Asterisk
- [ ] Asterisk instalado (`sudo apt install asterisk`)
- [ ] Versão confirmada com `asterisk -V` (desejável v18+)
- [ ] Asterisk inicia sem erros: `sudo asterisk -vvvvr`
- [ ] `sip.conf` de exemplo copiado para `/etc/asterisk/`
- [ ] `extensions.conf` de exemplo copiado para `/etc/asterisk/`
- [ ] `sip reload` e `dialplan reload` na consola sem erros
- [ ] `sip show peers` mostra os users 3000, 3001, 4000, 4001, etc
- [ ] `videosupport=yes` adicionado ao `[general]` do `sip.conf`

### 1.3 Softphones
- [ ] Linphone instalado no host (Windows ou Linux)
- [ ] Linphone instalado na VM (opcional, mas útil para testes)
- [ ] Conta SIP configurada no Linphone do host (ex: user 3001, proxy 192.168.56.101)
- [ ] Conta SIP configurada no 2º softphone (ex: user 4001)
- [ ] Ambos aparecem como registados em `sip show peers`

### 1.4 Teste inicial
- [ ] Chamada 3001 → 4001 estabelece
- [ ] Áudio nos dois sentidos funciona
- [ ] Se áudio apenas num sentido: aplicar `directmedia=no` e `icesupport=yes`
- [ ] Chamada 3001 → 600 (echo test) funciona
- [ ] Chamada 3001 → 1000 (demo) funciona

### 1.5 Ferramentas auxiliares
- [ ] Wireshark instalado na VM (ver FAQ — evita bug do host-only no Windows)
- [ ] `sox` instalado: `sudo apt install sox libsox-fmt-all`
- [ ] `dos2unix` instalado (para caso edites em Windows)
- [ ] Pasta criada para ficheiros do projeto (ex: `/home/mint/sound/`)
- [ ] Permissões OK: `chmod 755` na pasta, `chmod 644` nos ficheiros
- [ ] Variável global `PATH` no `extensions.conf` aponta para a pasta certa

---

## Fase 2 — Menu principal + Opção 1 (Caller ID)

### 2.1 Estrutura do IVR
- [ ] Contexto `[ivr_main]` (ou nome à escolha) criado no `extensions.conf`
- [ ] Extensão do IVR = menor nº de aluno do grupo, faz `Goto(ivr_main,s,1)`
- [ ] `Ringing()` + `Wait(3)` + `Answer()` implementados (3s antes de atender)
- [ ] Loop do menu com `Background()` + `WaitExten()` + `Goto(menu)`
- [ ] Tratamento de `i` (invalid) e `t` (timeout)
- [ ] Contador global de chamadas `CALLS` incrementado no início

### 2.2 Ficheiro de áudio do menu
- [ ] Texto do menu escrito (PT, EN ou misto)
- [ ] Áudio gerado (Google TTS, soundoftext.com, ou gravação própria)
- [ ] Convertido para `.gsm` mono: `sox input.mp3 output.gsm channels 1`
- [ ] Ficheiro copiado para pasta do projeto com permissões corretas
- [ ] Menu toca corretamente quando se liga à extensão do IVR

### 2.3 Opção 1 — Caller ID
- [ ] Extensão `1` implementada com `SayDigits(${CALLERID(num)})`
- [ ] Após anúncio, volta ao menu principal
- [ ] Testado: ligar de 3001, premir 1 → ouve "3 0 0 1"

### 2.4 Opção 0 — Hangup
- [ ] Extensão `0` com `Playback(vm-goodbye)` + `Hangup()`
- [ ] Testado: premir 0 desliga limpamente

---

## Fase 3 — Opção 2 (Lunar Landing Game)

### 3.1 Preparação AGI
- [ ] Decidir linguagem (Python recomendado para este perfil)
- [ ] Instalar biblioteca: `pip install pyst2` (expõe módulo `asterisk.agi`)
- [ ] Script `lunar_game.agi` criado em `/home/mint/sound/`
- [ ] Shebang correto: `#!/usr/bin/python3`
- [ ] Permissões de execução: `chmod +x lunar_game.agi`
- [ ] Line endings Unix (NÃO Windows): verificar com `file lunar_game.agi`

### 3.2 Lógica do jogo
- [ ] Valores iniciais: altitude=2350, velocity=−470, fuel=600, g=−5
- [ ] Loop principal com condição `altitude > 0 and fuel > 0`
- [ ] Input com `get_data()` ou equivalente, timeout 10s, máx 2 dígitos
- [ ] Input vazio (timeout) → burn=0 (conforme enunciado)
- [ ] Saturação: burn ∈ [0, 75], limitado também ao fuel disponível
- [ ] Física: `altitude += velocity*dt + (burn+g)*dt²/2` — correto
- [ ] Física: `velocity += (burn+g)*dt` — correto
- [ ] Detecção de crash: `altitude < 0` durante o loop
- [ ] Detecção de landing safe: `altitude == 0 and velocity == 0`
- [ ] Detecção de no-fuel crash: calcular `v = -sqrt(v² - 2g*altitude)`

### 3.3 Interface telefónica
- [ ] Anúncio de altitude, velocidade, fuel em cada iteração (SayNumber)
- [ ] Valores negativos anunciados como "menos X"
- [ ] Ficheiros `enter-fuel.gsm`, `crashed.gsm`, `landed-safely.gsm` criados
- [ ] Resultado do jogo escrito em variável do canal (ex: `GAME_RESULT`)

### 3.4 Integração no dialplan
- [ ] Extensão `2` chama `AGI(${PATH}/lunar_game.agi)`
- [ ] Após o AGI, leitura da variável `GAME_RESULT`
- [ ] Incremento de `WINS`/`LOSSES` (globais) e `WINS_CALL`/`LOSSES_CALL` (chamada)
- [ ] Retorno ao menu principal após o jogo

### 3.5 Testes do jogo
- [ ] Sequência de 52's consegue aterragem segura (ver `success.txt`)
- [ ] Burn 0 sempre → crash (gravidade)
- [ ] Burn 75 sempre → esgota fuel → crash calculado pela fórmula
- [ ] Timeout sem input → burn=0 (não crasha o AGI)
- [ ] Input inválido (ex: letras) não crasha o AGI

---

## Fase 4 — Opções 3 e 4 (Estatísticas + Euromilhões)

### 4.1 Estatísticas (Opção 3)
- [ ] Variáveis globais `WINS`, `LOSSES` inicializadas a 0 em `[globals]`
- [ ] Variáveis `WINS_CALL`, `LOSSES_CALL` resetadas a 0 no início de cada chamada
- [ ] Extensão `3` implementada com `Playback` + `SayNumber` para cada contador
- [ ] Ficheiros de som: "jogos ganhos nesta chamada", "jogos perdidos nesta chamada", "total ganhos", "total perdidos"
- [ ] Testado: após 2 jogos (1 ganho, 1 perdido) → estatísticas corretas
- [ ] Testado: contadores totais persistem entre chamadas

### 4.2 Euromilhões — AGI de scraping (Opção 4)
- [ ] Script `euromilhoes.agi` criado
- [ ] `requests` instalado (`pip install requests`)
- [ ] `beautifulsoup4` instalado (`pip install beautifulsoup4`)
- [ ] Inspecionado o HTML de `jogossantacasa.pt/web/SCCartazResult/` para identificar seletores
- [ ] Extração funciona: 5 números + 2 estrelas
- [ ] Tratamento de erro (site em baixo, timeout, HTML mudou) → som de erro
- [ ] Números anunciados com `say_number` ou equivalente
- [ ] Ficheiro "and-stars" ou "e-estrelas" gravado

### 4.3 Integração no dialplan
- [ ] Extensão `4` chama `AGI(${PATH}/euromilhoes.agi)`
- [ ] Retorno ao menu principal

### 4.4 Testes
- [ ] Chamada à opção 4 devolve os números corretos (comparar com o site)
- [ ] Sem internet → fallback não crasha o Asterisk

---

## Fase 5 — Empacotamento, testes finais e entrega

### 5.1 Captura de tráfego com Wireshark
- [ ] Captura de REGISTER (SIP) durante registo de softphone
- [ ] Captura de INVITE → 100 → 180 → 200 → ACK numa chamada
- [ ] Captura de SDP dentro do INVITE (codecs negociados)
- [ ] Captura de fluxo RTP durante a chamada (ambos os sentidos)
- [ ] Captura de BYE → 200 no fim da chamada
- [ ] Screenshots guardados para o relatório

### 5.2 Testes end-to-end
- [ ] Chamar de 3001 → ext do IVR, testar TODAS as 5 opções (1, 2, 3, 4, 0) seguidas
- [ ] Chamar de 4001 → mesma coisa
- [ ] Chamada simultânea: 3001 ↔ 4001 direta (não passa pelo IVR)
- [ ] Jogar 3 jogos seguidos e confirmar estatísticas
- [ ] Deixar o menu tocar sem premir tecla → repete corretamente
- [ ] Premir tecla inválida (ex: 5) → mensagem e volta ao menu

### 5.3 Relatório
- [ ] Instruções de instalação desde o ZIP (passo a passo)
- [ ] Lista de dependências: bibliotecas Python, pacotes apt, ficheiros de som
- [ ] Screenshots do Wireshark com explicação dos protocolos
- [ ] Descrição do dialplan (contextos, extensões, fluxo)
- [ ] Descrição dos AGI scripts
- [ ] Screenshots do Linphone em chamada com o IVR
- [ ] Nomes e nºs dos alunos do grupo

### 5.4 Empacotamento final
- [ ] `sip.conf` modificado incluído
- [ ] `extensions.conf` modificado incluído
- [ ] Todos os ficheiros `.gsm` customizados incluídos
- [ ] Scripts AGI (`lunar_game.agi`, `euromilhoes.agi`) incluídos
- [ ] Relatório em PDF incluído
- [ ] ZIP criado e testado: descompactar em máquina limpa e confirmar estrutura
- [ ] Upload no Fénix antes da deadline

---

## Quizzes individuais (10/20 da nota!)

- [ ] Aluno 1 — Quiz 1 respondido no Fénix
- [ ] Aluno 1 — Quiz 2 respondido no Fénix
- [ ] Aluno 2 — Quiz 1 respondido no Fénix
- [ ] Aluno 2 — Quiz 2 respondido no Fénix
- [ ] Aluno 3 — Quiz 1 respondido no Fénix (se aplicável)
- [ ] Aluno 3 — Quiz 2 respondido no Fénix (se aplicável)

### Preparação para quizzes
- [ ] Revisão RFC 3261 (SIP): métodos, respostas, fluxo REGISTER/INVITE
- [ ] Revisão RFC 4566 (SDP): formato, campos m=, a=, c=
- [ ] Revisão RFC 3550 (RTP): cabeçalho, sequência, timestamp, SSRC
- [ ] Revisão RFC 3551 (RTP profile AV): payload types
- [ ] Analisar captura Wireshark própria com cada um destes protocolos

---

## Armadilhas verificadas (antes de entregar)

- [ ] Permissões de ficheiros dão acesso de leitura ao user `asterisk`
- [ ] Pastas com permissão de execução (para search)
- [ ] Nenhum script AGI tem line endings Windows (`^M`)
- [ ] Não uso `Playback` onde devia ser `Background` (menu tem de poder ser interrompido)
- [ ] Variáveis globais declaradas com `Set(GLOBAL(X)=...)`, não `Set(X=...)`
- [ ] `directmedia=no` caso áudio falhe entre softphones
- [ ] Ficheiros de som em mono 8kHz (`sox ... channels 1`)
- [ ] Jogo não entra em loop infinito se input for vazio
- [ ] Jogo trata corretamente o caso de burn > fuel disponível

---

## Notas livres (usar durante o projeto)

```
(escreve aqui problemas encontrados, soluções, links úteis)




```
