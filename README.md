# Controle de Estoque – Brigada de Emergência

Painel de controle à vista dos materiais da brigada, com dados ao vivo no Firebase (Firestore).

**Painel online:** https://sneytavell.github.io/controle-de-estoque-brigada/

## O que o painel faz

- **Qualquer pessoa com o link** vê os indicadores, os gráficos, a situação do estoque e o inventário.
- **Quem entra (com Google ou com e-mail e senha) e está cadastrado como editor** pode:
  - registrar **entrada** e **saída** de estoque (o sistema não deixa a saída passar do saldo);
  - alterar o **mínimo** de cada item;
  - cadastrar itens de estoque e equipamentos novos;
  - editar quantidade, localização e observação do inventário;
  - atualizar os extintores em área;
  - ver o **histórico de movimentações** (quem fez, quando, saldo antes e depois).
- O alerta de mínimo, os gráficos e os cartões atualizam na hora, para todo mundo que estiver com o painel aberto.

## Arquivos

| Arquivo | O que é |
|---|---|
| `index.html` | O painel (GitHub Pages). |
| `firestore.rules` | Regras de segurança do Firestore: todos leem, só editores gravam. |
| `dados-iniciais.json` | Dados da planilha de 26/11/2026, usados uma única vez para preencher o banco. |
| `Inventarios_dos_bombeiros.xlsx` | Planilha original, com o alerta de mínimo na aba Estoque. |

## Configuração no Firebase (uma vez só)

No [console do Firebase](https://console.firebase.google.com/), projeto **inventario-174c8**:

1. **Firestore Database → Criar banco de dados**: escolha o modo de produção e a região `southamerica-east1` (São Paulo).
2. **Firestore Database → Regras**: apague o conteúdo, cole o arquivo `firestore.rules` inteiro e clique em **Publicar**.
3. **Authentication → Começar → Método de login**: ative o **Google** e o **E-mail/senha**.
   - Para criar a conta de e-mail/senha de alguém: **Authentication → Usuários → Adicionar usuário** (e-mail + senha inicial). A pessoa pode trocar a senha pelo botão "Esqueci minha senha" no painel.
   - Recomendado: em **Authentication → Configurações → Ações do usuário**, desmarque **Ativar criação (inscrição)**, para que só você crie contas de e-mail/senha.
4. **Authentication → Configurações → Domínios autorizados**: adicione `sneytavell.github.io`.
5. **Cadastrar editores**: em Firestore Database → Dados, crie a coleção **`editores`** e adicione um documento cujo **ID do documento** seja o e-mail Google do editor, **em letras minúsculas** (ex.: `fulano@gmail.com`). O documento pode ter só um campo, por exemplo `nome` = "Luiz". Repita para cada pessoa que pode editar.
6. Abra o painel, clique em **Entrar** e, como o banco está vazio, clique em **Importar dados da planilha**.

Para tirar a permissão de alguém, apague o documento da pessoa em `editores`.

## Observações

- A `apiKey` que aparece no `index.html` é a identificação pública do app web do Firebase. Ela não é uma senha: quem protege os dados são as regras do `firestore.rules`.
- O histórico de movimentações não pode ser alterado nem apagado pelo painel.
