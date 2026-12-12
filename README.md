# Agente de pedidos no WhatsApp

> Estudo de caso. O código-fonte não é publicado.

Cliente conversa, o agente monta o pedido, a operação recebe. O ponto do projeto não é "usar LLM":
é **não entregar a regra de negócio ao modelo**.

```
WhatsApp ──► gateway de mensagens ──► orquestração (agente)
                                          │  chamadas de ferramenta
                                          ▼
                                  servidor MCP (3 ferramentas)
                                          │  HTTP autenticado
                                          ▼
                                  API ──► banco relacional
                                  (cardápio, pedidos, status)
```

## As decisões que importam

**Preço nunca sai do modelo.** O modelo escolhe *quais* itens e *quantas* unidades; a API recalcula item
por item a partir do cardápio em banco. Se o modelo alucinar um preço, ele simplesmente não é usado.

**Identidade vem do evento, não da conversa.** O telefone do pedido é o identificador verificado entregue
pelo gateway. O modelo não pode escolher um número — fecha a porta para pedido em nome de terceiro.

**Três ferramentas, nada além.** Consultar cardápio, criar pedido e consultar status. Não existe
ferramenta de alterar preço nem de apagar pedido.

**Confirmação explícita antes de criar.** O agente coleta os itens, repete o resumo e só cria o pedido
depois do "sim".

**Valores em inteiros.** Preço em centavos no banco, sem ponto flutuante e sem erro de arredondamento.

**Estados explícitos.** Recebido → confirmado → em preparo → saiu para entrega / pronto para retirada →
concluído (ou cancelado). Cada transição é uma rota da API, não uma frase do agente.

## Stack

Automação low-code orquestrando o agente · modelo com chamada de ferramentas · servidor MCP próprio ·
API em Node.js/Express com token interno · PostgreSQL com schema versionado · importador de cardápio.

## Segurança

- Serviços escutam apenas em localhost; rotas de negócio exigem token interno.
- Nenhuma credencial versionada; configuração por variáveis de ambiente fora do repositório.
- Não processa pagamento, não controla estoque, não calcula frete por região — limites conscientes do MVP.

## O que eu faria a seguir

1. Testes de contrato das ferramentas antes de qualquer mudança de prompt.
2. Idempotência na criação do pedido, para retry não duplicar.
3. Disponibilidade por horário e imagem no catálogo.
4. Funil: conversa → carrinho → pedido criado → concluído.

## Autor

Luan Cardoso Barros Galvão — [portfólio](https://luangalvaoxd.github.io) · luangalvao.data@gmail.com
