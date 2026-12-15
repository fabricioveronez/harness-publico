# Lente: especificação de pipeline

Lente que a `especificar-pipeline` impõe ao `brainstorm` no Modo Criação. Diz o que levantar,
quando um item é pergunta e quando é inferência, e o que a análise crítica (Fase 2) procura. O
Protocolo de rigor do `brainstorm` continua valendo item a item.

## Fato ou escolha

Cada lacuna é de um de dois tipos, e o tipo decide o que fazer com ela:

| Tipo | O que é | O que fazer | Exemplos |
|---|---|---|---|
| **Fato** | Tem uma resposta certa, encontrável no projeto ou numa fonte externa | Inferir (**Inferido**, com o arquivo de origem) ou consultar (**Verificado**, com fonte e data) | porta da aplicação, namespace dos manifests, se o registry aceita identidade federada, validade padrão de uma credencial do provedor |
| **Escolha** | Mais de uma resposta é válida e a consequência é operacional ou de segurança | Perguntar | como é o rollback, o que acontece com execuções simultâneas, se a credencial é federada ou estática |

A busca informa a escolha e nunca a substitui. "O provedor aceita credencial de curta duração"
é fato **Verificado**; "a pipeline usa credencial de curta duração" é escolha do usuário, mesmo
quando a busca torna uma opção mais segura. Escolha sem resposta do usuário vai para a rodada de
confirmação, com a opção recomendada marcada.

## Temas que sempre são escolha

Estes temas são perguntados ou confirmados em todo projeto, porque nenhum arquivo os decide e
cada um muda a forma da pipeline ou a superfície de ataque dela:

1. **Ambientes e promoção**: quantos, em que ordem, onde há aprovação humana.
2. **Eventos de disparo**: o que dispara cada pipeline e como a versão do artefato é nomeada.
3. **Comportamento em proposta de mudança**: o que roda e o que nunca roda (publicar, implantar,
   ler segredo) numa execução vinda de PR.
4. **Gates**: o que bloqueia o avanço. Um gate cuja ferramenta não existe no projeto fica
   **Em aberto**, com a escolha da ferramenta destravada na implementação.
5. **Identidade**: credencial federada ou estática para cada destino, com o fato verificado
   sobre o que o destino aceita.
6. **Dados sensíveis**: para cada dado que a pipeline guarda, quem pode ler, quem fornece o
   valor e como ele é renovado.
7. **Rollback**: como voltar à versão anterior e quem dispara.
8. **Concorrência**: execução nova cancela a anterior? Um deploy em andamento pode ser cancelado?
9. **Restrições de tempo e orçamento**: tempo máximo e regra de economia de execução.
10. **Critério de entrega**: o que, verificado fora da plataforma de CI, prova a entrega, inclusive
    a verificação depois de implantar.

Tema que o projeto torna inaplicável (sem deploy, não há rollback) entra como "Não definido" com o
motivo, e o motivo aparece na consolidação.

## Perguntas

- Uma pergunta por tema. Tempo, orçamento e concorrência são três perguntas, não uma.
- A opção recomendada vem primeiro, com o impacto de cada opção em uma linha.
- Em múltipla escolha, as opções se combinam entre si. Uma opção do tipo "só X, nada além" vira
  pergunta própria de sim ou não.
- Trade-off que o usuário talvez não conheça (federada × estática, promoção automática ×
  aprovação) recebe uma ou duas linhas de explicação antes das opções.

## Análise crítica (Fase 2)

Além da análise geral do `brainstorm`, procure nas escolhas feitas:

- **Promoção sem gate**: versão chegando a um ambiente que serve usuários sem nenhum bloqueio
  antes.
- **Segredo ao alcance de PR**: dado sensível legível por uma execução vinda de proposta de
  mudança ou de fork.
- **Privilégio além da entrega**: identidade com acesso maior que o estágio precisa (credencial
  de admin para aplicar manifests num namespace).
- **Credencial que vence sem dono**: dado sensível com validade e sem renovação definida; a
  pipeline quebra em silêncio quando ele expira.
- **Rollback nunca exercitado**: caminho de volta que só existe no papel.
- **Critério de entrega dentro da plataforma**: "o job ficou verde" no lugar de um fato
  verificável fora dela.

## Da consolidação ao documento

A consolidação é agrupada pelas seções de `template-spec-pipeline.md`, e cada linha já leva o ID
que vai receber (`GATE-`, `SEC-`, `DATA-`, `REQ-`). Assim, a tabela validada vira o documento
sem reinterpretação: cada item do documento corresponde a uma linha validada.

Estado da consolidação → marcação no documento:

| Estado | Marcação |
|---|---|
| Decidido (resposta na entrevista ou confirmação na rodada, inclusive do padrão recomendado) | `[usuário]` |
| Inferido (só fato; escolha nunca termina neste estado) | `[projeto]` |
| Verificado | `[busca: fonte, AAAA-MM-DD]` |
| Em aberto | item na seção Pendências, com o motivo e o que destrava |
