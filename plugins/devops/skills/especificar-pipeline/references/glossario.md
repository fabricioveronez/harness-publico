# Glossário

Significado fixo dos termos de `docs/pipeline.md`. A implementação traduz cada termo para o
mecanismo da plataforma; se o termo for usado com outro sentido, a tradução erra em silêncio.

| Termo | Significa | Não confundir com | Seção |
|---|---|---|---|
| **Pipeline** | Um fluxo automatizado com propósito próprio (CI da aplicação, deploy, infraestrutura, release). Um projeto costuma ter mais de uma | O arquivo de configuração — uma pipeline pode virar um ou vários arquivos | 1 |
| **Evento de disparo** | O que inicia uma pipeline: mudança na branch principal, proposta de mudança (PR/MR), tag de versão, manual, agendamento, conclusão de outra pipeline | Nome de evento de uma plataforma (`push`, `merge_request_event`) | 1 |
| **Estágio** | Unidade de trabalho com entrega própria e verificável (validar, empacotar, implantar em staging) | Um comando ou um passo — vários comandos formam um estágio | 2 |
| **Artefato** | O que um estágio produz e outro consome: imagem de container, pacote, binário, plano de infraestrutura | Log ou relatório de teste | 2, 4 |
| **Gate** | Condição que bloqueia o avanço até ser satisfeita: teste, análise de segurança, cobertura, aprovação humana | Uma condicional qualquer de execução ("roda só na branch principal" é regra de disparo, não gate) | 3 |
| **Bypass** | Quem pode passar por cima de um gate e em que condição | Desligar o gate | 3 |
| **Ambiente** | Destino onde uma versão roda, com configuração e acessos próprios (staging, produção) | Branch — a branch principal pode alimentar vários ambientes | 4 |
| **Promoção** | O mesmo artefato avançando de um ambiente para o próximo, sem rebuild | Novo build para cada ambiente (se o projeto faz assim, registre como restrição com o motivo) | 4 |
| **Aprovação humana** | Gate em que uma pessoa autorizada libera o avanço | Revisão de código da proposta de mudança | 3, 4 |
| **Rollback** | Como voltar à versão anterior de um ambiente | Reverter o commit | 4 |
| **Identidade da pipeline** | Com quem a pipeline age ao acessar repositório, registry, nuvem | A conta pessoal de quem disparou | 5 |
| **Credencial federada** | Credencial de curta duração emitida na hora para a execução, por confiança entre a plataforma de CI e o destino; não há segredo guardado | Token estático com prazo longo | 5 |
| **Credencial estática** | Segredo de longa duração guardado na plataforma (chave de API, token, senha). Exige rotação | — | 5, 6 |
| **Privilégio mínimo** | O menor nível de acesso que cumpre a entrega do estágio | "Acesso de leitura em tudo" | 5 |
| **Dado sensível** | Valor que a pipeline guarda e cujo vazamento dá acesso a algo (token, chave, credencial de cluster). É descrito pelo que é e por quem pode lê-lo | O nome da variável ou do secret que o guarda — esse é mecanismo | 6 |
| **Orçamento de execução** | Limite de quanto a pipeline pode consumir (minutos, créditos, máquina própria) e a regra para economizar | O número de minutos do plano — esse é o valor da plataforma | 7 |
| **Tempo máximo** | Duração aceitável de uma execução, acima da qual ela é interrompida ou vira alerta | Timeout de um comando isolado | 7 |
| **Concorrência** | Regra para execuções simultâneas: quantas podem rodar ao mesmo tempo e o que acontece com a anterior | Paralelismo de estágios dentro de uma execução | 7 |
| **Critério de entrega** | Fato verificável fora da plataforma de CI que prova que a pipeline entregou | "O job ficou verde" | 8 |
