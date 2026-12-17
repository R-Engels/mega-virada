# Mega-Sena Potenza — V. 2.50 (Nuvem 24h Padrão)

Aplicação 100% estática para gestão e conferência de bolões da Mega da Virada, gerador estatístico com regras recomendadas oficiais Caixa, conferência visual integrada e impressão óptica de volantes oficiais (83×185mm).

Hospedada gratuitamente no **GitHub Pages** e sincronizada em tempo real (celular e computador 24h) via **Google Firebase Realtime Database**.

---

## 🌐 Acesso Online (GitHub Pages)

- **Link da Aplicação:** [https://r-engels.github.io/mega-virada/](https://r-engels.github.io/mega-virada/)
- **Repositório GitHub:** [https://github.com/R-Engels/mega-virada](https://github.com/R-Engels/mega-virada)

---

## ⚡ Como Ativar o GitHub Pages no Repositório

Caso o link exiba erro 404, ative a publicação nas configurações do repositório:
1. Acesse: [https://github.com/R-Engels/mega-virada/settings/pages](https://github.com/R-Engels/mega-virada/settings/pages)
2. Em **"Build and deployment"** → **Source**: selecione **Deploy from a branch**.
3. Em **Branch**: selecione **`main`** e diretório **`/ (root)`**.
4. Clique em **Save**.
5. Aguarde cerca de 30 a 60 segundos para o deploy automático ser concluído.

---

## ☁️ Sincronização em Tempo Real na Nuvem (Google Firebase)

A sincronização 24h na nuvem já está pré-configurada e ativa por padrão no banco:
`https://bolao-potenza-virada-default-rtdb.firebaseio.com`

Ao abrir a aplicação no celular ou computador, ela conecta automaticamente via WebSocket em tempo real. Qualquer aposta criada, sorteada ou pagamento registrado reflete instantaneamente em todos os dispositivos conectados.

---

## 🎯 Principais Recursos (V. 2.50)

1. **Lista Oficial de Jogos Impressa Ampliada (`35px` / Letras Pretas) + Estatísticas Integradas**:
   - Cartões em 2 colunas largas com dezenas maiores (`35px` / fonte `17px`, letras pretas em fundo branco com borda preta) e bloco completo de estatísticas na mesma folha (Cobertura `01–60`, Paridade, Anti-Divisão `>31`, Pares Únicos, Quadrantes `Q1..Q4`, Mapa de Calor e Top 10 / Zeradas).
2. **Lista de Participantes Limpa (Sem Nomes Pré-Definidos)**:
   - Removida a lista pré-definida de nomes do estado inicial e da nuvem; apenas participantes cadastrados pelo operador aparecem no seletor.
2. **Sincronização Prioritária API Oficial Caixa + Auto-Conferência no Último Concurso**:
   - Consulta paralela da API oficial Caixa (`servicebus2.caixa.gov.br`) e espelho selecionando sempre o maior concurso (sem atrasos de espelhos), com conferência visual automática do último concurso ao abrir ou atualizar a página.
2. **Calibração Óptica Física Real — Volante Tradicional Caixa (`81,5 × 140 mm`, 2 jogos/folha)**:
   - Medidas milimétricas calibradas diretamente no volante físico oficial (`18,5 × 61,5 mm` por quadro, `25,0 mm` entre jogos, barra única inferior `Qtd 6..15` e `Teimosinha`, separação automática de folhas para jogos de 6 vs 7+ dezenas).
2. **Motor Estatístico Calibrado (Empirical Bayes + EWMA Era Moderna), Steiner 2-Opt e Novo Recorde `12→6 Quina` (38 Jogos)**:
   - Calibração Empirical Bayes James-Stein (60% Era Moderna `#1115+` + 40% EWMA adaptativo `HL=650`, prior `M=800`) validada em backtesting causal multi-horizonte e permutação nula (`p = 0,0033`), preservando cobertura `60/60` e equilíbrio rigoroso dos 4 quadrantes.
   - Empacotamento Steiner com construção guiada por pares, reparo `Ov3+ = 0` até 333 jogos, busca exata 60-candidatos e Cross-Game 2-Opt invariante em frequência/quadrantes.
   - Suporte completo a regras de `6..20` dezenas no volante e sorteador, correção de métricas em carteiras mistas (`7+6`), prêmios múltiplos na conferência e numeração limpa nos volantes após exclusões.
2. **Impressão Separada: Mega-Sena Tradicional (Dia a Dia) vs Mega da Virada**:
   - Seletor dedicado de folha na impressão óptica com perfis independentes (`83×185mm` dia a dia vs folha especial da Mega da Virada, sem Teimosinha), jogos por volante configuráveis (`1–3`), calibração isolada e ajuste automático de orientação A4 (`Paisagem`/`Retrato`) sem corte.
2. **Sincronização Automática Caixa ao Abrir (CORS Corrigido + Preenchimento de Lacunas)**:
   - Atualiza automaticamente os sorteios mais recentes e intermediários faltantes direto da API oficial Caixa / espelho CORS ao abrir o aplicativo, mantendo o semáforo e a data do próximo sorteio sempre atualizados.
2. **Semáforo "Melhor Momento de Jogar" (Concurso Atual), Steiner Packing e Tendência Globo Moderno (`#1115+`) Padrão**:
   - Avalia automaticamente o próximo concurso atual (acumulada, Final 0/5 com bônus +22% e recomendação direta de aguardar ou entrar forte).
   - Steiner-Packing SA (`Ov3+ = 0`) com **Tendência Globo Moderno (`#1115+`)** ativa por padrão em toda a geração de jogos, preservando cobertura `60/60` dezenas.
2. **Montador por Orçamento (60/60 Dezenas) & Fechamento Estritamente Manual**:
   - Montagem automática por orçamento cobrindo todas as 60 dezenas via Steiner Packing (`⚖️ Misto Inteligente 7+6 dez.`, `🎯 Steiner 6 dez.` e `🔥 Steiner 7 dez.`).
   - Fechamento matemático (6, 7 ou 8 dezenas × Quadra/Quina/Sena) mantido em seção manual opcional (`✋ Fechamento Manual`), sem atalhos enganosos de "quentes/balanceadas" e liberando `⚡ Gerar Fechamento` somente após seleção manual de `k + 1` dezenas.
2. **Backtesting Histórico (3.087 Concursos) e Fechamentos Matemáticos (6, 7 ou 8 Dezenas)**:
   - Simulador histórico instantâneo de todas as apostas contra todos os concursos passados da Mega-Sena (incluindo prêmios múltiplos oficiais Caixa para jogos de 7 e 8 dezenas).
   - Gerador de fechamentos matemáticos para 7 a 20 dezenas em jogos de **6, 7 ou 8 números** com garantia verificada de Quadra ou Quina, cálculo de economia e envio direto para o bolão.
2. **Impressão Óptica A4 Reestruturada (Scanner Caixa 83×185mm)**:
   - Prévia visual proporcional sem cortes com grade guia Caixa (`01..60` e `Qtd`) na tela, mantendo a impressão física 100% limpa para o sensor óptico.
   - Layout A4 Paisagem blindado contra cortes de margem e páginas em branco, além de calibração milimétrica e teste de alinhamento funcionais.
2. **Alerta Visual de Cotas Incompletas e Recálculo Automático ao Excluir Jogos**:
   - Destaque visual em vermelho e âmbar em caso de participante com cotas acima dos jogos registrados (ex: 2 cotas = 8 jogos, mas apenas 4 cadastrados), com alertas no controle de cotas, badge no participante e alerta no KPI.
   - Recálculo automático de cotas ao excluir jogos: se jogos suficientes forem removidos (ex: exclusão de 4 jogos), a cota diminui automaticamente e atualiza as cotas do bolão.
2. **Barra de Atalhos Fixa no Celular e Cabeçalho Otimizado**:
   - Barra de navegação e atalhos (Bolão, Registrar & Sortear, Jogos, Estatísticas, Impressão) fixa no topo no celular, cabeçalho limpo sem ícone MS e indicador de nuvem compacto (apenas bolinha verde).
2. **Numeração Contínua e Prévia sem Duplicações**:
   - Cada jogo é numerado de acordo com a sequência global do bolão (1, 2, 3, 4, 5...) no cabeçalho do volante óptico, e a prévia na tela exibe apenas o volante real sem blocos redundantes.
2. **Cabeçalho Exclusivo de Dados no Volante Impresso**:
   - Identificação padronizada apenas no topo do volante (`1: NOME:  dezenas`), deixando o corpo e as grades 100% livres de textos que possam interferir na leitora da Caixa.
2. **Impressão Óptica em Lote A4 Paisagem (3 Volantes por Folha)**:
   - Layout travado em A4 Landscape (297x210mm) com 3 volantes oficiais Caixa (83x185mm) lado a lado na mesma folha sem quebra indesejada.
2. **Identificação de Participante e Jogo no Volante Impresso**:
   - Cabeçalho e seções de cada volante (J1, J2, J3) impressos com o nome do participante, número do jogo e dezenas em zonas seguras de leitura óptica.
2. **Volante Caixa em 4 Quadrantes Oficiais**:
   - Marcação rápida dividida nos quadrantes Q1 (01–25), Q2 (06–30), Q3 (31–55) e Q4 (36–60).
2. **Completar Aposta Staged**:
   - Ao marcar de 1 a 5 dezenas e clicar em "Completar no Cartão", o sistema preenche as dezenas restantes diretamente no cartão para conferência e aprovação do operador antes de salvar no bolão.
3. **Sorteador com Regra Recomendada Oficial**:
   - Geração balanceada com cobertura prioritária de dezenas zeradas no bolão, pares inéditos e bloqueio de jogos duplicados.
4. **Conferência Visual Direta no Registro de Jogos**:
   - Conferência integrada na própria tabela de jogos com destaque luminoso neon para dezenas sorteadas (`.ball.hit`), atenuação das não sorteadas (`.ball.dim`) e badges de premiação (Sena, Quina e Quadra).
   - Marcação das dezenas sorteadas diretamente no cartão volante (`★`).
5. **Destaque em Jogos / Meta**:
   - Alerta visual em vermelho pulsante quando o participante ainda não completou os jogos da sua cota.
6. **Mapa de Calor Oficial em 4 Quadrantes**:
   - Distribuição das 60 dezenas com escala de cores Excel tricolor (Verde → Amarelo → Vermelho).
7. **Impressão Óptica A4**:
   - Renderização SVG milimétrica dos volantes oficiais Caixa (83×185mm) para leitoras lotéricas.
