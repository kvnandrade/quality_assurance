# Trabalho Acadêmico - Monitoramento Contínuo de Performance

## Empresa fictícia: E-Fecaf Global

**Tema:** Solução completa de monitoramento contínuo de performance para e-commerce utilizando Prometheus, Grafana, Alertmanager, JMeter e Locust.

**Objetivo do material:** Apresentação acadêmica com linguagem profissional, clara e objetiva, pronta para copiar e colar no PowerPoint ou Canva.

---

# Versão pronta para copiar e colar no PowerPoint ou Canva

## SLIDE 1 - Capa

### Título
**Monitoramento Contínuo de Performance para E-commerce**

### Subtítulo
**Solução com Prometheus, Grafana, Alertmanager, JMeter e Locust**

### Identificação
- **Empresa:** E-Fecaf Global
- **Aluno:** [Inserir nome do aluno]
- **Disciplina:** [Inserir nome da disciplina]
- **Data:** [Inserir data da apresentação]

### Sugestão visual
Imagem de fundo com operação de e-commerce, painel de métricas ou centro de monitoramento. Usar cores corporativas como azul escuro, branco e verde para transmitir tecnologia, confiabilidade e estabilidade.

### Observações do apresentador
Este slide deve transmitir uma apresentação corporativa, com aparência executiva. Evite excesso de texto e mantenha o título em destaque.

### Roteiro de fala
"Bom dia/boa noite. Meu nome é [nome do aluno] e hoje vou apresentar uma proposta de monitoramento contínuo de performance para a empresa fictícia E-Fecaf Global, um e-commerce que enfrenta problemas de lentidão, indisponibilidade e perda de vendas em períodos de alto tráfego. A proposta utiliza ferramentas modernas como Prometheus, Grafana, Alertmanager, JMeter e Locust para aumentar a visibilidade operacional, antecipar falhas e melhorar a experiência dos clientes."

### Tempo estimado
15 segundos.

---

## SLIDE 2 - Introdução

### Texto do slide
**Contexto do problema**

A E-Fecaf Global é uma empresa de e-commerce que apresenta instabilidade em momentos críticos, especialmente durante campanhas promocionais, datas sazonais e picos de acesso.

**Principais impactos identificados**
- Lentidão no carregamento de páginas e finalização de compras.
- Quedas do sistema durante promoções.
- Perda de vendas por abandono de carrinho.
- Reclamações de clientes em canais digitais.
- Dificuldade para identificar rapidamente a causa dos problemas.

**Necessidade**

Implantar monitoramento contínuo, testes de performance e alertas automáticos para garantir disponibilidade, performance e previsibilidade operacional.

### Sugestão visual
Gráfico simples demonstrando aumento de acessos durante promoções e queda de conversão quando o tempo de resposta aumenta. Pode incluir um funil de vendas com perdas no checkout.

### Observações do apresentador
Relacione performance com impacto financeiro. O foco não é apenas técnico: lentidão e indisponibilidade afetam receita, reputação e confiança do cliente.

### Roteiro de fala
"A E-Fecaf Global sofre com problemas comuns em e-commerces de grande porte: lentidão em promoções, quedas de sistema, indisponibilidade e dificuldade para encontrar gargalos. Esses problemas impactam diretamente o negócio, porque um cliente que não consegue navegar ou finalizar uma compra tende a abandonar o carrinho e procurar um concorrente. Além disso, a falta de monitoramento em tempo real faz com que a equipe técnica atue de forma reativa, muitas vezes descobrindo o problema apenas depois das reclamações dos usuários. Por isso, a empresa precisa de uma solução estruturada de observabilidade e testes de performance."

### Tempo estimado
25 segundos.

---

## SLIDE 3 - Principais Desafios

### Texto do slide
**Desafios enfrentados pela E-Fecaf Global**

1. **Lentidão**
   - Páginas demoram para carregar.
   - Checkout apresenta atrasos.
   - APIs respondem lentamente em horários de pico.

2. **Indisponibilidade**
   - Quedas durante campanhas promocionais.
   - Interrupção do processo de compra.
   - Perda de confiança dos usuários.

3. **Falta de visibilidade**
   - Ausência de métricas centralizadas.
   - Baixa capacidade de identificar gargalos.
   - Dificuldade para correlacionar falhas entre sistemas.

4. **Falta de alertas**
   - Equipe descobre incidentes tardiamente.
   - Tempo elevado para resposta e recuperação.
   - Alto risco de prejuízo em períodos críticos.

### Sugestão visual
Matriz de problemas com quatro quadrantes: Performance, Disponibilidade, Visibilidade e Alertas. Usar ícones de relógio, servidor, lupa e sino.

### Observações do apresentador
Mostre que os desafios estão conectados. A falta de visibilidade aumenta o tempo de diagnóstico, e a ausência de alertas aumenta o impacto do incidente.

### Roteiro de fala
"Os principais desafios da E-Fecaf Global podem ser agrupados em quatro pontos. O primeiro é a lentidão, que afeta páginas, APIs e checkout. O segundo é a indisponibilidade, que interrompe a jornada de compra e compromete a confiança do cliente. O terceiro é a falta de visibilidade, pois a empresa não possui indicadores centralizados para entender o comportamento dos sistemas em tempo real. Por fim, há a falta de alertas automáticos, o que faz com que a equipe descubra problemas tarde demais. Em um e-commerce, cada minuto de indisponibilidade pode representar perda direta de receita."

### Tempo estimado
25 segundos.

---

## SLIDE 4 - Solução Proposta

### Texto do slide
**Arquitetura de monitoramento contínuo**

A solução proposta combina coleta de métricas, visualização em tempo real, alertas automáticos e testes de performance.

**Fluxo de monitoramento**

1. Aplicações, servidores, banco de dados e APIs expõem métricas.
2. O Prometheus coleta e armazena essas métricas periodicamente.
3. O Grafana apresenta dashboards executivos e técnicos.
4. O Alertmanager envia alertas quando limites críticos são ultrapassados.
5. JMeter e Locust simulam usuários para validar capacidade e estabilidade.

**Resultado esperado**

Maior previsibilidade, rápida identificação de gargalos, redução de incidentes e melhoria da experiência do cliente.

### Sugestão visual
Diagrama de arquitetura:
Usuários -> E-commerce/API -> Exporters/Métricas -> Prometheus -> Grafana -> Alertmanager -> E-mail/Slack/Teams.
Ao lado, incluir JMeter e Locust gerando carga sobre o ambiente.

### Observações do apresentador
Explique a arquitetura como um ciclo contínuo: medir, visualizar, alertar, testar, corrigir e melhorar.

### Roteiro de fala
"A proposta é criar uma arquitetura de monitoramento contínuo. As aplicações, servidores, APIs e banco de dados passam a expor métricas. O Prometheus coleta essas informações de forma periódica e centralizada. O Grafana transforma os dados em dashboards para acompanhamento em tempo real. O Alertmanager fica responsável por enviar alertas automáticos quando alguma condição crítica é atingida. Além disso, JMeter e Locust serão utilizados para testes de estresse, simulando grandes volumes de usuários e permitindo validar se a infraestrutura suporta eventos como Black Friday."

### Tempo estimado
30 segundos.

---

## SLIDE 5 - Prometheus

### Texto do slide
**O que é**

Prometheus é uma plataforma open source de monitoramento e coleta de métricas, amplamente utilizada em ambientes modernos, microsserviços, cloud e Kubernetes.

**Como funciona**
- Coleta métricas por meio do modelo pull.
- Consulta endpoints HTTP expostos pelas aplicações e exporters.
- Armazena séries temporais.
- Permite consultas com a linguagem PromQL.
- Integra-se ao Alertmanager para disparo de alertas.

**Benefícios**
- Monitoramento em tempo real.
- Alta flexibilidade para métricas técnicas e de negócio.
- Identificação rápida de anomalias.
- Base sólida para observabilidade e melhoria contínua.

### Sugestão visual
Imagem ou ícone do Prometheus ao centro, com setas vindas de aplicação, banco de dados, servidor e API. Inserir exemplo de métrica: `http_request_duration_seconds`.

### Observações do apresentador
Deixe claro que Prometheus é o núcleo de coleta e armazenamento das métricas, mas não substitui dashboards nem testes de carga.

### Roteiro de fala
"O Prometheus será o núcleo da solução de monitoramento. Ele é uma ferramenta open source que coleta métricas em intervalos definidos e armazena esses dados como séries temporais. Na prática, aplicações, servidores e serviços expõem endpoints com métricas, e o Prometheus consulta esses endpoints periodicamente. Com a linguagem PromQL, a equipe consegue analisar indicadores como latência, consumo de CPU, memória, taxa de erro e disponibilidade. O principal benefício é permitir que a empresa enxergue o comportamento do ambiente em tempo real e identifique anomalias antes que elas se transformem em grandes incidentes."

### Tempo estimado
30 segundos.

---

## SLIDE 6 - Grafana

### Texto do slide
**O que é**

Grafana é uma plataforma de visualização de dados utilizada para criar dashboards interativos a partir de fontes como Prometheus.

**Dashboards recomendados**
- Visão executiva de disponibilidade e vendas impactadas.
- Tempo médio de resposta por página e API.
- Uso de CPU, memória, disco e rede.
- Taxa de erro por serviço.
- Quantidade de requisições por minuto.
- Status do checkout e pagamentos.

**Visualização em tempo real**

Permite acompanhar a saúde do e-commerce durante promoções, identificar tendências e tomar decisões rápidas.

### Sugestão visual
Mockup de dashboard com painéis de disponibilidade, latência, CPU, memória, erros e requisições por minuto. Usar cores verde, amarelo e vermelho para status.

### Observações do apresentador
Destaque que o Grafana facilita a comunicação entre áreas técnicas e executivas, pois transforma dados técnicos em indicadores compreensíveis.

### Roteiro de fala
"O Grafana é responsável por transformar as métricas coletadas pelo Prometheus em dashboards visuais. Isso facilita a interpretação dos dados por equipes técnicas, gestores e áreas de negócio. Por exemplo, durante uma promoção, a empresa pode acompanhar em tempo real a disponibilidade do site, o tempo de resposta do checkout, o volume de requisições, a taxa de erro e o uso da infraestrutura. Assim, o Grafana ajuda a equipe a tomar decisões rápidas, como escalar servidores, ativar cache ou priorizar a correção de um serviço crítico."

### Tempo estimado
25 segundos.

---

## SLIDE 7 - Alertmanager

### Texto do slide
**Alertas automáticos**

O Alertmanager recebe alertas gerados pelo Prometheus e organiza o envio de notificações para os responsáveis.

**Canais de notificação**
- E-mail corporativo.
- Microsoft Teams, Slack ou Google Chat.
- Sistemas de chamados.
- Integração com ferramentas de plantão.

**Escalonamento**
- Alerta inicial para equipe de operações.
- Escalonamento para DevOps em incidentes críticos.
- Acionamento de liderança em indisponibilidade prolongada.

**Benefício principal**

Reduz o tempo de detecção e resposta a incidentes.

### Sugestão visual
Fluxo: Prometheus detecta problema -> Alertmanager agrupa alerta -> Notificação para equipe -> Ação corretiva. Incluir ícone de sino ou alerta.

### Observações do apresentador
Explique que alertas precisam ser objetivos e acionáveis. Um bom alerta deve indicar o que está acontecendo, onde e qual a severidade.

### Roteiro de fala
"O Alertmanager complementa o Prometheus no processo de resposta a incidentes. Quando uma regra crítica é atingida, como CPU acima de 85% ou disponibilidade abaixo de 99%, o Prometheus envia o alerta ao Alertmanager. A partir disso, o Alertmanager agrupa, classifica e encaminha a notificação para os canais adequados, como e-mail, Teams, Slack ou sistema de chamados. Também é possível criar regras de escalonamento, acionando inicialmente a operação e, em casos graves, equipes de DevOps e liderança técnica. Isso reduz o tempo entre a detecção do problema e o início da correção."

### Tempo estimado
30 segundos.

---

## SLIDE 8 - Métricas Monitoradas

### Texto do slide
**Métricas essenciais para a E-Fecaf Global**

| Métrica | Objetivo | Exemplo de uso |
|---|---|---|
| Tempo de resposta | Medir velocidade percebida pelo usuário | Checkout deve responder em até 2 segundos |
| Latência | Avaliar atraso em APIs e serviços | Identificar APIs lentas em horários de pico |
| Disponibilidade | Controlar estabilidade do e-commerce | Manter disponibilidade acima de 99% |
| CPU | Medir carga dos servidores | Detectar saturação de processamento |
| Memória | Avaliar consumo dos serviços | Identificar vazamentos ou falta de recursos |
| Taxa de erros | Medir falhas em requisições | Alertar quando erros superarem 5% |

### Sugestão visual
Tabela visual ou painel com cards. Usar indicadores em formato de velocímetro ou semáforo.

### Observações do apresentador
Conecte cada métrica com impacto no cliente ou no negócio. Métricas não devem ser acompanhadas apenas por curiosidade técnica.

### Roteiro de fala
"As métricas monitoradas foram escolhidas por sua relação direta com performance, disponibilidade e experiência do cliente. O tempo de resposta indica se o usuário percebe o site como rápido ou lento. A latência ajuda a identificar atrasos em APIs e integrações. A disponibilidade mede se o serviço está acessível. CPU e memória indicam a saúde dos servidores e ajudam a prever saturação. Já a taxa de erros mostra falhas nas requisições, como erros 500, falhas no checkout ou problemas em pagamentos. O objetivo é criar uma visão completa da saúde do e-commerce."

### Tempo estimado
30 segundos.

---

## SLIDE 9 - Dashboards

### Texto do slide
**Indicadores principais**

O dashboard central da E-Fecaf Global deve apresentar:

- Disponibilidade geral do e-commerce.
- Tempo médio e percentil 95 de resposta.
- Taxa de erro por serviço.
- Requisições por minuto.
- Status do checkout.
- Status do pagamento.
- Uso de CPU, memória, disco e rede.
- Alertas ativos e histórico de incidentes.

**Benefícios operacionais**
- Visão em tempo real da operação.
- Diagnóstico mais rápido.
- Priorização de incidentes críticos.
- Comunicação mais clara entre áreas.
- Base histórica para planejamento de capacidade.

### Sugestão visual
Criar uma tela com quatro áreas:
1. Saúde geral.
2. Performance.
3. Infraestrutura.
4. Incidentes e alertas.

### Observações do apresentador
Sugira dois tipos de dashboards: um executivo, com indicadores de negócio e disponibilidade; e outro técnico, com detalhes de infraestrutura e APIs.

### Roteiro de fala
"Os dashboards são a principal interface de acompanhamento da operação. Para a E-Fecaf Global, o ideal é criar pelo menos dois tipos de painéis. O primeiro é executivo, com disponibilidade, impacto em vendas, número de pedidos e status geral do ambiente. O segundo é técnico, com detalhes de tempo de resposta, percentil 95, taxa de erro, consumo de recursos e alertas ativos. Essa separação é importante porque cada público precisa de uma visão diferente, mas todos devem trabalhar com a mesma fonte confiável de dados."

### Tempo estimado
25 segundos.

---

## SLIDE 10 - Configuração de Alertas

### Texto do slide
**Exemplos reais de alertas**

| Condição | Severidade | Ação recomendada |
|---|---|---|
| CPU acima de 85% por 5 minutos | Alta | Verificar saturação e escalar servidores |
| Memória acima de 90% por 5 minutos | Alta | Investigar vazamento de memória ou aumentar recursos |
| Tempo de resposta acima de 2 segundos | Crítica | Avaliar APIs, banco de dados e cache |
| Disponibilidade abaixo de 99% | Crítica | Acionar plano de incidente |
| Taxa de erro acima de 5% | Crítica | Identificar serviço com falha e aplicar correção |

**Exemplo de regra Prometheus**

```yaml
groups:
  - name: e-fecaf-alertas
    rules:
      - alert: AltoUsoCPU
        expr: avg(rate(node_cpu_seconds_total{mode!="idle"}[5m])) * 100 > 85
        for: 5m
        labels:
          severity: alta
        annotations:
          summary: "Uso de CPU acima de 85%"
          description: "Servidores da E-Fecaf Global com CPU elevada por mais de 5 minutos."
```

### Sugestão visual
Tabela de alertas com cores por severidade. Adicionar um exemplo de notificação: "ALERTA CRÍTICO: tempo de resposta do checkout acima de 2s".

### Observações do apresentador
Explique que os limites devem ser ajustados com base no histórico real do ambiente e nos SLAs da empresa.

### Roteiro de fala
"A configuração de alertas transforma o monitoramento em uma ferramenta de ação. Neste exemplo, foram definidos limites críticos para CPU, memória, tempo de resposta, disponibilidade e taxa de erro. Se a CPU ficar acima de 85% por mais de cinco minutos, a equipe deve verificar saturação e considerar escalabilidade. Se a memória passar de 90%, pode haver vazamento ou dimensionamento insuficiente. Se o tempo de resposta ultrapassar dois segundos, principalmente no checkout, a situação deve ser tratada como crítica. Esses alertas ajudam a reduzir o tempo de detecção e resposta, evitando que o problema seja percebido primeiro pelo cliente."

### Tempo estimado
35 segundos.

---

## SLIDE 11 - Testes de Estresse com JMeter

### Texto do slide
**Conceito**

Apache JMeter é uma ferramenta utilizada para testes de carga, estresse e performance em aplicações web, APIs e serviços.

**Como executar**
1. Definir os cenários críticos: home, busca, produto, carrinho, checkout e pagamento.
2. Configurar usuários virtuais simultâneos.
3. Definir tempo de execução e ramp-up.
4. Executar o teste em ambiente controlado.
5. Analisar tempo de resposta, throughput e erros.

**Benefícios**
- Identifica limite de capacidade.
- Ajuda a validar infraestrutura antes de promoções.
- Permite comparar performance antes e depois de otimizações.
- Gera relatórios técnicos detalhados.

### Sugestão visual
Fluxo de teste: Planejamento -> Execução -> Métricas -> Gargalos -> Otimização. Inserir imagem de relatório do JMeter ou gráfico de tempo de resposta.

### Observações do apresentador
Enfatize que testes de estresse devem ser planejados e executados em ambiente controlado, para evitar impacto em usuários reais.

### Roteiro de fala
"O JMeter será utilizado para simular carga sobre os principais fluxos do e-commerce. A equipe pode criar cenários como acessar a página inicial, pesquisar produtos, visualizar detalhes, adicionar ao carrinho e finalizar a compra. Em seguida, define-se a quantidade de usuários simultâneos, o tempo de execução e a curva de crescimento da carga. Ao final, o JMeter fornece dados como tempo médio de resposta, throughput e taxa de erros. Isso permite descobrir o limite real do sistema antes de uma promoção, reduzindo o risco de falhas em produção."

### Tempo estimado
30 segundos.

---

## SLIDE 12 - Testes de Estresse com Locust

### Texto do slide
**Conceito**

Locust é uma ferramenta de teste de carga baseada em Python, usada para simular usuários reais acessando sistemas web e APIs.

**Vantagens**
- Cenários escritos em código Python.
- Facilidade para modelar comportamento real de usuários.
- Execução distribuída para altos volumes.
- Interface web simples para acompanhar o teste em tempo real.
- Boa integração com pipelines DevOps.

**Comparação com JMeter**

| Critério | JMeter | Locust |
|---|---|---|
| Abordagem | Interface gráfica e planos de teste | Código Python |
| Facilidade inicial | Boa para usuários não programadores | Melhor para equipes com Python |
| Escalabilidade | Boa | Muito boa em execução distribuída |
| Cenários complexos | Possível, porém mais visual | Mais flexível por ser código |

### Sugestão visual
Tabela comparativa JMeter x Locust e ícone de Python ao lado do Locust.

### Observações do apresentador
Explique que JMeter e Locust não competem obrigatoriamente; eles podem ser complementares, conforme o perfil da equipe e o tipo de teste.

### Roteiro de fala
"O Locust também será usado para testes de estresse, mas com uma abordagem diferente. Enquanto o JMeter trabalha muito bem com planos de teste visuais, o Locust permite escrever o comportamento dos usuários em Python. Isso é útil para cenários mais complexos, nos quais o usuário navega, pesquisa, adiciona produtos ao carrinho e finaliza a compra de forma dinâmica. Outra vantagem é a execução distribuída, permitindo simular grandes volumes de acessos. Para a E-Fecaf Global, JMeter e Locust podem ser usados de forma complementar: JMeter para testes estruturados e relatórios, e Locust para cenários programáveis e escaláveis."

### Tempo estimado
35 segundos.

---

## SLIDE 13 - Simulação de Black Friday

### Texto do slide
**Cenário proposto**

Simulação de uma campanha de Black Friday com crescimento progressivo de carga.

**Quantidade de usuários simultâneos**
- Fase 1: 1.000 usuários simultâneos.
- Fase 2: 5.000 usuários simultâneos.
- Fase 3: 10.000 usuários simultâneos.
- Fase 4: 20.000 usuários simultâneos em pico controlado.

**Objetivos do teste**
- Validar estabilidade do site.
- Medir capacidade do checkout.
- Identificar gargalos em APIs e banco de dados.
- Confirmar comportamento de autoscaling.
- Avaliar tempo de resposta sob carga extrema.

**Resultados esperados**
- Disponibilidade acima de 99%.
- Tempo de resposta médio abaixo de 2 segundos.
- Taxa de erro abaixo de 5%.
- Checkout funcional durante todo o teste.

### Sugestão visual
Gráfico de rampa de usuários simultâneos ao longo do tempo, com marcações para cada fase. Adicionar linha de limite para tempo de resposta de 2 segundos.

### Observações do apresentador
Reforce que a simulação deve representar o comportamento real dos clientes, e não apenas gerar acessos artificiais à página inicial.

### Roteiro de fala
"Para validar a solução, propomos uma simulação de Black Friday com crescimento progressivo de carga. O teste começa com mil usuários simultâneos e evolui para cinco mil, dez mil e vinte mil usuários em pico controlado. O objetivo é entender como o ambiente se comporta em diferentes níveis de demanda, principalmente nos fluxos de maior impacto para o negócio: busca, página de produto, carrinho, checkout e pagamento. Espera-se manter disponibilidade acima de 99%, tempo médio de resposta abaixo de dois segundos e taxa de erro inferior a 5%. Caso esses indicadores não sejam atingidos, os dados coletados indicarão exatamente onde otimizar."

### Tempo estimado
35 segundos.

---

## SLIDE 14 - Gargalos Encontrados

### Texto do slide
**Exemplos plausíveis de gargalos identificados**

1. **Banco de dados**
   - Consultas SQL sem índice.
   - Alto tempo de resposta em buscas de produtos.
   - Bloqueios em transações de pedido.

2. **Servidores**
   - CPU acima de 85% durante picos.
   - Memória acima de 90% em serviços de catálogo.
   - Falta de escalabilidade automática.

3. **APIs**
   - API de checkout com latência acima de 2 segundos.
   - Erros 500 em integração com pagamento.
   - Limite de conexões simultâneas insuficiente.

4. **Rede**
   - Lentidão na comunicação com serviços externos.
   - Ausência de CDN para conteúdo estático.
   - Gargalo em balanceador de carga.

### Sugestão visual
Diagrama da jornada do pedido com pontos de gargalo destacados em vermelho: catálogo, busca, carrinho, checkout, pagamento e banco de dados.

### Observações do apresentador
Apresente os gargalos como resultados da análise, não como suposições aleatórias. Eles devem estar conectados às métricas e testes realizados.

### Roteiro de fala
"Com o monitoramento e os testes de estresse, a E-Fecaf Global consegue identificar gargalos de forma objetiva. Um exemplo é o banco de dados, onde consultas sem índice podem elevar o tempo de resposta da busca de produtos. Nos servidores, CPU e memória podem atingir níveis críticos durante picos. Nas APIs, o checkout pode apresentar latência acima de dois segundos ou erros na integração com pagamentos. Na rede, a ausência de CDN pode tornar o carregamento de imagens e arquivos estáticos mais lento. Esses gargalos mostram que a performance depende de toda a arquitetura, e não apenas da aplicação principal."

### Tempo estimado
30 segundos.

---

## SLIDE 15 - Propostas de Otimização

### Texto do slide
**Ações recomendadas**

1. **Balanceamento de carga**
   - Distribuir requisições entre múltiplos servidores.
   - Evitar sobrecarga em uma única instância.

2. **Cache**
   - Cache de páginas, produtos, sessões e consultas frequentes.
   - Redução de carga no banco de dados.

3. **Otimização de consultas SQL**
   - Criação de índices.
   - Revisão de queries lentas.
   - Paginação e redução de consultas desnecessárias.

4. **Escalabilidade horizontal**
   - Adicionar novas instâncias automaticamente.
   - Preparar o ambiente para picos de acesso.

5. **CDN**
   - Distribuir imagens, scripts e arquivos estáticos.
   - Reduzir latência para clientes em diferentes regiões.

### Sugestão visual
Mapa de otimização ligando cada gargalo a uma solução. Exemplo: "Banco lento -> índices e cache"; "conteúdo estático lento -> CDN".

### Observações do apresentador
Explique que as otimizações devem ser priorizadas por impacto e evidência. Primeiro corrigir o que afeta checkout, pagamento e disponibilidade.

### Roteiro de fala
"Com base nos gargalos encontrados, a proposta de otimização envolve cinco frentes principais. O balanceamento de carga distribui as requisições e evita sobrecarga em um único servidor. O cache reduz o número de consultas repetidas e melhora a velocidade de páginas e produtos. A otimização de SQL corrige consultas lentas, cria índices e reduz bloqueios. A escalabilidade horizontal permite adicionar novas instâncias durante picos de acesso. Por fim, a CDN melhora a entrega de imagens, scripts e arquivos estáticos para clientes em diferentes localidades. Essas ações devem ser priorizadas principalmente nos fluxos que geram receita, como checkout e pagamento."

### Tempo estimado
35 segundos.

---

## SLIDE 16 - Benefícios Esperados

### Texto do slide
**Resultados para a E-Fecaf Global**

- Redução de indisponibilidade em períodos críticos.
- Melhoria do tempo de resposta do site e das APIs.
- Aumento da estabilidade em campanhas promocionais.
- Detecção proativa de incidentes.
- Menor tempo médio de resposta e recuperação.
- Maior satisfação dos clientes.
- Redução de abandono de carrinho.
- Aumento das vendas e da confiança na marca.

**Valor estratégico**

O monitoramento contínuo transforma a operação de reativa para preventiva e orientada por dados.

### Sugestão visual
Gráfico "antes e depois" mostrando redução de incidentes, redução de tempo de resposta e aumento de disponibilidade. Pode incluir indicadores executivos em cards.

### Observações do apresentador
Conecte benefícios técnicos com benefícios de negócio. A melhoria de performance deve ser apresentada como vantagem competitiva.

### Roteiro de fala
"Os benefícios esperados vão além da área técnica. Com monitoramento contínuo, a empresa reduz indisponibilidade, melhora o tempo de resposta, detecta incidentes de forma proativa e diminui o tempo de recuperação. Para o cliente, isso significa uma navegação mais rápida, checkout mais confiável e menos frustração. Para o negócio, significa menor abandono de carrinho, maior conversão e aumento da confiança na marca. A principal mudança é cultural e operacional: a empresa deixa de atuar apenas quando o problema acontece e passa a tomar decisões preventivas com base em dados."

### Tempo estimado
30 segundos.

---

## SLIDE 17 - Conclusão

### Texto do slide
**Resumo da solução**

A proposta para a E-Fecaf Global integra:
- Prometheus para coleta e análise de métricas.
- Grafana para dashboards e visualização em tempo real.
- Alertmanager para alertas automáticos e escalonamento.
- JMeter e Locust para testes de performance e estresse.

**Resultados esperados**
- Maior disponibilidade.
- Redução de gargalos.
- Melhor experiência do usuário.
- Mais previsibilidade em eventos promocionais.
- Apoio à tomada de decisão técnica e executiva.

**Próximos passos**
1. Implantar coleta de métricas nos serviços críticos.
2. Criar dashboards técnicos e executivos.
3. Definir regras de alerta e responsáveis.
4. Executar testes de estresse periódicos.
5. Revisar continuamente capacidade, performance e SLAs.

### Sugestão visual
Imagem de roadmap em cinco etapas: Métricas -> Dashboards -> Alertas -> Testes -> Otimização contínua.

### Observações do apresentador
Finalize reforçando que monitoramento contínuo é um processo permanente, não uma ação pontual.

### Roteiro de fala
"Concluímos que a E-Fecaf Global precisa de uma solução integrada de monitoramento, visualização, alertas e testes de performance. O Prometheus coleta métricas, o Grafana apresenta os dados em tempo real, o Alertmanager notifica as equipes e JMeter e Locust validam a capacidade do ambiente. Com isso, a empresa ganha mais disponibilidade, reduz gargalos, melhora a experiência do usuário e se prepara melhor para períodos de alta demanda. Como próximos passos, recomenda-se implantar métricas nos serviços críticos, criar dashboards, configurar alertas, executar testes periódicos e manter um ciclo contínuo de otimização."

### Tempo estimado
30 segundos.

---

## SLIDE 18 - Referências Bibliográficas

### Texto do slide
**Referências**

- APACHE SOFTWARE FOUNDATION. *Apache JMeter User Manual*. Disponível em: https://jmeter.apache.org/usermanual/
- GRAFANA LABS. *Grafana Documentation*. Disponível em: https://grafana.com/docs/grafana/latest/
- LOCUST. *Locust Documentation*. Disponível em: https://docs.locust.io/
- PROMETHEUS AUTHORS. *Prometheus Documentation*. Disponível em: https://prometheus.io/docs/
- PROMETHEUS AUTHORS. *Alertmanager Documentation*. Disponível em: https://prometheus.io/docs/alerting/latest/alertmanager/
- GOOGLE. *Site Reliability Engineering: How Google Runs Production Systems*. O'Reilly Media, 2016.
- HUMBLE, Jez; FARLEY, David. *Continuous Delivery: Reliable Software Releases through Build, Test, and Deployment Automation*. Addison-Wesley, 2010.
- NEWMAN, Sam. *Building Microservices*. O'Reilly Media, 2021.

### Sugestão visual
Layout limpo com lista de referências em fonte legível. Pode incluir pequenos ícones das ferramentas utilizadas.

### Observações do apresentador
Este slide normalmente não exige leitura completa. Use para demonstrar base técnica e acadêmica da apresentação.

### Roteiro de fala
"Por fim, estas são as principais referências utilizadas para fundamentar a proposta, incluindo as documentações oficiais do Prometheus, Grafana, Alertmanager, JMeter e Locust, além de obras reconhecidas sobre confiabilidade, entrega contínua e arquitetura de sistemas. Essas fontes reforçam as boas práticas aplicadas na solução apresentada."

### Tempo estimado
15 segundos.

---

# Roteiro completo de vídeo - até 5 minutos

## Objetivo do vídeo
Apresentar de forma direta e profissional a solução de monitoramento contínuo de performance para a E-Fecaf Global, demonstrando problema, arquitetura, ferramentas, testes, gargalos, otimizações e benefícios.

## Duração total estimada
Aproximadamente 5 minutos.

## Roteiro por tempo

### 0:00 a 0:15 - Abertura
"Olá, meu nome é [nome do aluno] e esta apresentação aborda uma solução de monitoramento contínuo de performance para a E-Fecaf Global, uma empresa fictícia de e-commerce que enfrenta lentidão, quedas de sistema e perda de vendas em períodos de alto tráfego."

### 0:15 a 0:45 - Problema e impactos
"O principal problema da empresa é a falta de visibilidade em tempo real sobre a saúde dos sistemas. Durante promoções e datas como Black Friday, o site apresenta lentidão, indisponibilidade e falhas no checkout. Isso gera abandono de carrinho, reclamações de clientes e impacto financeiro direto, pois cada minuto de instabilidade pode representar perda de receita."

### 0:45 a 1:25 - Solução proposta
"A solução proposta combina cinco ferramentas modernas. O Prometheus será responsável pela coleta e armazenamento das métricas. O Grafana permitirá a criação de dashboards em tempo real. O Alertmanager enviará alertas automáticos para as equipes responsáveis. Já o JMeter e o Locust serão utilizados para testes de estresse e validação da capacidade do ambiente. Essa arquitetura cria um ciclo contínuo de medição, visualização, alerta, teste e otimização."

### 1:25 a 2:10 - Métricas e dashboards
"As principais métricas monitoradas serão tempo de resposta, latência, disponibilidade, uso de CPU, uso de memória e taxa de erros. Essas métricas serão exibidas em dashboards técnicos e executivos. O dashboard executivo mostrará disponibilidade, impacto em vendas e saúde geral da operação. O dashboard técnico exibirá APIs lentas, consumo de recursos, erros por serviço e histórico de alertas. Dessa forma, a empresa consegue tomar decisões com base em dados confiáveis."

### 2:10 a 2:55 - Alertas automáticos
"A configuração de alertas é essencial para reduzir o tempo de resposta a incidentes. Serão criados alertas para CPU acima de 85%, memória acima de 90%, tempo de resposta acima de dois segundos, disponibilidade abaixo de 99% e taxa de erro acima de 5%. Quando um limite for ultrapassado, o Alertmanager enviará notificações por e-mail, Teams, Slack ou sistema de chamados, com possibilidade de escalonamento para DevOps e liderança técnica."

### 2:55 a 3:40 - Testes com JMeter e Locust
"Para validar a infraestrutura antes de grandes promoções, serão executados testes de estresse com JMeter e Locust. O JMeter será usado para criar planos de teste estruturados e gerar relatórios de performance. O Locust, por ser baseado em Python, permitirá simular comportamentos mais dinâmicos e realistas de usuários. Na simulação de Black Friday, a carga será aumentada progressivamente de mil até vinte mil usuários simultâneos, avaliando estabilidade, checkout, APIs, banco de dados e tempo de resposta."

### 3:40 a 4:25 - Gargalos e otimizações
"Com os testes e o monitoramento, é possível identificar gargalos como consultas SQL lentas, CPU elevada, consumo excessivo de memória, APIs com latência acima do aceitável, falhas em integrações de pagamento e ausência de CDN. Para corrigir esses problemas, recomenda-se balanceamento de carga, uso de cache, otimização de consultas SQL, escalabilidade horizontal e implantação de CDN para conteúdo estático."

### 4:25 a 4:55 - Benefícios e conclusão
"Os benefícios esperados incluem redução de indisponibilidade, melhoria de performance, aumento da satisfação dos clientes, redução do abandono de carrinho e crescimento das vendas. A E-Fecaf Global deixa de atuar de forma reativa e passa a operar de maneira preventiva, orientada por dados. Conclui-se que o monitoramento contínuo é essencial para garantir estabilidade, competitividade e qualidade na experiência do usuário."

### 4:55 a 5:00 - Encerramento
"Obrigado pela atenção."

---

# Fala exata por slide com tempo estimado

| Slide | Tempo | Fala resumida para apresentação |
|---|---:|---|
| 1 | 15s | "Hoje apresento uma solução de monitoramento contínuo para a E-Fecaf Global, com foco em performance, disponibilidade e experiência do cliente." |
| 2 | 25s | "A empresa sofre com lentidão, quedas e perda de vendas em promoções. A falta de monitoramento impede respostas rápidas e aumenta o impacto financeiro." |
| 3 | 25s | "Os principais desafios são lentidão, indisponibilidade, falta de visibilidade e ausência de alertas automáticos." |
| 4 | 30s | "A arquitetura proposta coleta métricas com Prometheus, visualiza dados no Grafana, envia alertas com Alertmanager e valida capacidade com JMeter e Locust." |
| 5 | 30s | "O Prometheus coleta métricas em séries temporais e permite consultas com PromQL, sendo a base do monitoramento." |
| 6 | 25s | "O Grafana transforma métricas em dashboards para acompanhamento técnico e executivo em tempo real." |
| 7 | 30s | "O Alertmanager envia notificações automáticas e permite escalonamento conforme a severidade do incidente." |
| 8 | 30s | "As métricas principais são tempo de resposta, latência, disponibilidade, CPU, memória e taxa de erros." |
| 9 | 25s | "Os dashboards centralizam indicadores e ajudam a diagnosticar incidentes, priorizar ações e planejar capacidade." |
| 10 | 35s | "Alertas serão configurados para CPU acima de 85%, memória acima de 90%, resposta acima de 2 segundos, disponibilidade abaixo de 99% e erro acima de 5%." |
| 11 | 30s | "O JMeter simula carga nos fluxos críticos, como busca, carrinho, checkout e pagamento." |
| 12 | 35s | "O Locust permite cenários em Python e simulações distribuídas, complementando o JMeter." |
| 13 | 35s | "A simulação de Black Friday aumenta a carga de mil até vinte mil usuários simultâneos para validar estabilidade." |
| 14 | 30s | "Os gargalos esperados incluem banco de dados, servidores, APIs e rede." |
| 15 | 35s | "As otimizações recomendadas são balanceamento, cache, SQL otimizado, escalabilidade horizontal e CDN." |
| 16 | 30s | "Os benefícios são menor indisponibilidade, melhor performance, satisfação do cliente e aumento das vendas." |
| 17 | 30s | "A solução integra monitoramento, dashboards, alertas e testes para uma operação preventiva e orientada por dados." |
| 18 | 15s | "As referências incluem documentações oficiais das ferramentas e obras sobre confiabilidade e arquitetura." |

**Tempo total estimado:** aproximadamente 8 minutos e 5 segundos para apresentação completa. Para vídeo de até 5 minutos, usar o roteiro condensado da seção anterior.

---

# Sugestões de imagens e gráficos por slide

| Slide | Sugestão de imagem ou gráfico |
|---|---|
| 1 | Fundo com e-commerce, servidores ou dashboard de monitoramento. |
| 2 | Gráfico relacionando aumento de latência com queda de conversão. |
| 3 | Matriz com quatro desafios: lentidão, indisponibilidade, visibilidade e alertas. |
| 4 | Diagrama de arquitetura com Prometheus, Grafana, Alertmanager, JMeter e Locust. |
| 5 | Fluxo de coleta de métricas pelo Prometheus. |
| 6 | Mockup de dashboard Grafana com painéis em tempo real. |
| 7 | Fluxo de alerta: regra -> Alertmanager -> notificação -> equipe. |
| 8 | Tabela ou cards com métricas principais e status por cor. |
| 9 | Dashboard dividido em visão executiva e visão técnica. |
| 10 | Tabela de alertas com severidade e ações recomendadas. |
| 11 | Gráfico de teste de carga com usuários virtuais e tempo de resposta. |
| 12 | Comparativo visual JMeter x Locust. |
| 13 | Rampa de usuários simultâneos para Black Friday. |
| 14 | Jornada do pedido com gargalos destacados. |
| 15 | Mapa de soluções: gargalo identificado -> ação corretiva. |
| 16 | Gráfico antes/depois de disponibilidade, erros e latência. |
| 17 | Roadmap de implantação em cinco etapas. |
| 18 | Lista limpa de referências com ícones das ferramentas. |

---

# Observações gerais do apresentador

1. **Tom de apresentação:** profissional, objetivo e orientado a resultados.
2. **Público-alvo:** professores, avaliadores acadêmicos e executivos de uma empresa de e-commerce.
3. **Foco principal:** mostrar que monitoramento contínuo não é apenas uma prática técnica, mas uma estratégia para reduzir perdas, melhorar experiência do cliente e apoiar decisões de negócio.
4. **Cuidado com tempo:** para apresentação completa, usar todos os roteiros por slide; para vídeo de até 5 minutos, usar o roteiro condensado.
5. **Dica visual:** usar poucos textos por slide e deixar os detalhes para a fala. Priorizar diagramas, cards e gráficos.
6. **Sugestão de identidade visual:** azul escuro para confiança, verde para estabilidade, amarelo para atenção e vermelho para incidentes críticos.
7. **Recomendação de layout:** manter títulos grandes, usar ícones simples e evitar blocos longos de texto dentro do slide.

---

# Revisão dos requisitos do professor

| Requisito solicitado | Status | Evidência no material |
|---|---|---|
| Criar trabalho acadêmico completo | Atendido | Documento estruturado com 18 slides e conteúdo profissional. |
| Linguagem profissional, clara e objetiva | Atendido | Texto com tom corporativo e acadêmico. |
| Contexto da E-Fecaf Global | Atendido | Slides 2, 3, 4 e roteiro de vídeo. |
| Prometheus | Atendido | Slide 5 e arquitetura no Slide 4. |
| Grafana | Atendido | Slide 6 e dashboards no Slide 9. |
| Alertmanager | Atendido | Slide 7 e configuração de alertas no Slide 10. |
| JMeter | Atendido | Slide 11 e roteiro de vídeo. |
| Locust | Atendido | Slide 12 e roteiro de vídeo. |
| Métricas monitoradas | Atendido | Slide 8. |
| Exemplos reais de alertas | Atendido | Slide 10, incluindo CPU, memória, tempo de resposta, disponibilidade e erro. |
| Simulação de Black Friday | Atendido | Slide 13. |
| Gargalos plausíveis | Atendido | Slide 14. |
| Propostas de otimização | Atendido | Slide 15. |
| Benefícios esperados | Atendido | Slide 16. |
| Conclusão | Atendido | Slide 17. |
| Referências bibliográficas | Atendido | Slide 18. |
| Roteiro completo de fala por slide | Atendido | Cada slide possui roteiro de fala. |
| Roteiro de vídeo até 5 minutos | Atendido | Seção específica com roteiro cronometrado. |
| Tempo de fala por slide | Atendido | Cada slide possui tempo estimado e tabela consolidada. |
| Sugestões de imagens e gráficos | Atendido | Em cada slide e tabela consolidada. |
| Observações do apresentador | Atendido | Em cada slide e seção geral. |
| Versão pronta para PowerPoint ou Canva | Atendido | Seção principal formatada para copiar e colar. |
| Checklist final | Atendido | Seção abaixo. |

---

# Checklist final para entrega

- [ ] Slides concluídos
- [ ] PDF exportado
- [ ] Vídeo gravado
- [ ] Link do vídeo gerado
- [ ] Trabalho pronto para entrega

---

# Recomendação final de uso

1. Copie cada seção "SLIDE" para um slide no PowerPoint ou Canva.
2. Use os blocos de "Texto do slide" como conteúdo visual.
3. Use o "Roteiro de fala" nas anotações do apresentador.
4. Use a tabela de imagens para escolher gráficos e ilustrações.
5. Para vídeo curto, grave usando o roteiro de até 5 minutos.
6. Antes da entrega, marque o checklist final e exporte a apresentação em PDF.
