Objetivo da Sprint: Entregar o desenvolvimento da API completo, telas do front-end estático responsivo com as funcionalidades em funcionamento e a integração com a API completa.


## Cronograma de entregas -  Sprint 5
> Prazo  |  Atividade |  Descrição  |
>--------|------------|-------------|
> 19/05/2026 | Desenvolvimento da API | Finalização das rotas complexas. |
> 20/05/2026 | Integração com a API | Conectar as telas desenvolvidas em Tailwind com o Back-end, garantindo que a experiência seja fluida, especialmente em dispositivos móveis. |
> 25/05/2026 | Mobile | Entrega das telas mobile codificadas e finalizadas. |
> 27/05/2026 | Testes | Correção de bugs e validação de segurança. |


***


## Detalhamento das Tarefas

### 1. Desenvolvimento da API
- Buscas Avançadas: Criar rotas que cruzam dados de várias tabelas e usam filtros (ex: relatórios).
- Integração com Banco: Garantir que o código da API converse perfeitamente com todas as tabelas criadas.
- Regras de Negócio: Programar validações rígidas e mensagens de erro para o usuário.
- Melhoria de Velocidade: Revisar o código para que as respostas da API sejam rápidas.


### 2. Integração com a API
- Consumo de Endpoints: Implementar as chamadas assíncronas para conectar os componentes de UI às rotas da API finalizadas em 19/05.
- Sincronização de Estados: Garantir que as informações enviadas pelos formulários (POST/PUT) reflitam imediatamente na tela sem necessidade de recarregar a página.
- Refinamento Mobile-First: Ajustar o comportamento de elementos dinâmicos (como modais e alertas) para que funcionem perfeitamente via toque, evitando sobreposições em telas pequenas.
- Tratamento de Feedback e Erros: Exibir mensagens de carregamento e notificações de erro/sucesso claras, orientando o usuário caso a conexão com a API falhe.


### 3. Mobile
- Codificação de Telas: Finalizar a implementação do código para as versões de smartphones, garantindo que a hierarquia visual esteja otimizada para o uso com uma única mão.
- Interatividade e Micro-interações: Implementar efeitos visuais de feedback, como estados de botões ao serem pressionados (active states), transições de carregamento (skeletons) e animações leves de navegação.
- Simulação de Fluxo Mobile: Configurar os links internos e a navegação (menus hambúrguer, barras inferiores ou botões de voltar) para que o usuário consiga percorrer toda a jornada da aplicação no dispositivo móvel.


### 4. Testes
- Teste Completo: Percorrer todas as jornadas do usuário (cadastrar, editar, excluir, buscar) para garantir que o front-end e o back-end estão em sintonia.
- Correção de Erros: Identificar e corrigir falhas críticas de lógica ou quebras de layout responsivo que surgiram durante a integração.
- Validação de Segurança: Verificar se as rotas protegidas da API realmente exigem autenticação e se não há vazamento de dados no console do navegador.