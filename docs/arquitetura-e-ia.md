# Arquitetura e IA: visão pública

Resumo das decisões de engenharia do Volte!Sempre. Não inclui código-fonte, credenciais, URLs internas nem dados de clientes.

## Multitenancy e segurança

- Toda tabela de negócio carrega `loja_id`; relações usam chaves compostas `(id, loja_id)` para impedir vínculo entre lojas.
- Row Level Security em todas as tabelas; permissões granulares por módulo (PDV, estoque, financeiro, equipe, etc.) para funcionários.
- Funções `SECURITY DEFINER` com `search_path` fixo e verificação de papel/permissão dentro da função.

## Operações transacionais e idempotentes

- Venda, entrada de estoque, cadastro de grade e cobranças passam por RPCs no Postgres.
- Cada operação recebe uma chave UUID: repetir a chamada (por oscilação de rede) devolve o resultado original em vez de duplicar a venda.
- Baixa de estoque por lote (FIFO) dentro da mesma transação da venda.

## Estoque escalável

- A tela de estoque não baixa o catálogo inteiro. Carrega primeiro os setores (agregados), depois as marcas do setor aberto, depois os produtos da marca em páginas de 40.
- Busca por nome, variação, SKU ou código de barras no banco, apoiada por índice `pg_trgm` e índice composto `(loja_id, codigo_barras)`.
- Produto pai com variações (tamanho, cor, numeração), cada uma com preço, custo, estoque e código próprios.

## Código de barras obrigatório

- Um trigger no Postgres garante que item vendável nunca fique sem código: se vier vazio, o banco gera um EAN-13 interno válido (prefixo 200 a 299, dígito verificador módulo 10) único dentro da loja.
- Backfill idempotente cobre produtos antigos.

## Bento (IA)

- **Code first**: parsers determinísticos para XML de NF-e, CSV, JSON e SQL; IA apenas onde código não resolve (foto, PDF escaneado, classificação semântica, conversa e análise financeira).
- **Confirmação humana**: propostas de cadastro e edição viram cards; nada é gravado sem confirmação.
- **Execução em segundo plano**: tarefas persistidas por loja e solicitante, com histórico, cancelamento e retentativas.
- **Fallback de modelos**: cadeia de modelos Gemini; falha ou indisponibilidade avança para o próximo.
- **Controle de uso**: consumo de tokens verificado por plano.
- **Isolamento**: o backend autentica o token da sessão e consulta apenas dados da loja do usuário.

## Pagamentos e notificações

- Asaas para assinaturas, subcontas e split; webhooks tratados de forma idempotente.
- Push via OneSignal, roteado por módulo e por perfil (dono recebe vendas, caixa e alertas de assinatura; todos recebem produto esgotado).

## Cliente

- PWA em React 19 com instalação no dispositivo, layouts dedicados para celular e desktop e leitura de código de barras por câmera.
