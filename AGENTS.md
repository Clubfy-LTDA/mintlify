# Instruções do projeto: Central de Ajuda do Clubfy

Site público em [ajuda.clubfy.me](https://ajuda.clubfy.me), feito no Mintlify. As páginas são arquivos MDX com frontmatter YAML e a configuração fica em `docs.json`. O Mintlify publica quando a `main` muda.

## A fonte é o brain

Regra de negócio se escreve em `Clubfy-LTDA/clubfy-brain`. Aqui só entra o que já está público:

- o que aparece no site no ar, [clubfy.me](https://clubfy.me);
- o que o brain marcar como `privacidade: publico`.

Hoje todo o brain é `interno`. Por isso, página nova de regra (prazo, taxa, reembolso, limite de plano) só entra depois que o documento de origem for liberado como público no brain. Proposta e decisão em aberto nunca entram.

## Tudo que está aqui é público

Todo arquivo deste repositório que não está no `.mintignore` vai ao ar, inclusive em `/llms-full.txt` e como `.md` de cada página. Não há área logada nem prévia privada.

- `hidden: true` não é privado: a página sai do menu e da busca, mas abre pela URL.
- Nada de material de operação, roteamento de suporte, nome de cliente sem autorização ou nota interna.
- Explique a funcionalidade, não a limitação de controle nem como contornar.
- Um fato, uma frase: prazo, taxa e preço se escrevem igual em todas as páginas. Tabela de planos não se copia: a página aponta para `clubfy.me/para-gestores#planos`.
- Imagem só de conta de demonstração, com nome, e-mail e documento fictícios; nada de QR Code válido nem cupom ativo.

## Onde a página mora

A pasta é o público: `gestores/` para quem organiza a comunidade, `participantes/` para membros e participantes de eventos. A raiz fica só com o que serve ao site inteiro (`index`). Página nova entra na navegação do `docs.json`, na aba da sua pasta.

Antes de mudar URL, nome de arquivo ou pasta, pergunte ao Gustavo. Toda URL que sai ganha redirect no `docs.json`.

## Marca

- Cores, fontes e logos vêm do brandbook (`clubfy-brain/marca/brandbook.md`) e do design system (`clubfy-prototypes/design-system/`). Não edite os SVG de `logo/` nem o `favicon.svg` à mão: copie de `design-system/assets/`.
- Laranja `#FF5B1F`, carvão `#23262E`, areia `#FBF6F1`. Outfit 500 nos títulos, Inter no texto.
- A personalização fica só no `docs.json`. Sem CSS nem JavaScript próprios.

## Texto

- Português do Brasil. "Você", nunca "o usuário". Frase curta, direta e calorosa.
- O nome é **Clubfy**, nunca em caixa-alta.
- Vocabulário: **gestor** (nunca "organizador" nem "admin"), **comunidade** (nunca "organização"), **membro** (nunca "assinante"), **participante** (quem tem ingresso de um evento). **Ingresso** é o objeto, **inscrição** é o ato.
- Sem travessão: use dois-pontos, vírgula, parênteses ou ponto. Datas absolutas.
- Botão e nome de tela em negrito: clique em **Criar comunidade**.
- Não mencionar outros produtos.
- `title` com até 50 caracteres e sem a palavra "Clubfy": o Mintlify acrescenta o nome do site ao título de toda página.

## Git

- Todo PR nasce de `main` e tem base `main`. Merge é do humano.
- Branch: `docs/<aaaa-mm-dd>-<assunto>`.
- Commits, PRs e páginas nunca levam crédito a ferramenta de IA.
