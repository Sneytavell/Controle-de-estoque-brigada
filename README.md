# Controle de Estoque – Brigada de Emergência

Painel de controle à vista dos materiais da brigada, com dados ao vivo no Firebase (Firestore).

**Painel online:** https://sneytavell.github.io/controle-de-estoque-brigada/

## O que o painel faz

- Organizado em abas no menu lateral (como o sistema de extintores): **Painel**, **Estoque**, **Movimentações**, **Inventário** e **Acessos** (só administrador). No celular, o menu vira uma barra no topo.
- **Acesso só com login** (matrícula + senha). Sem login, o site mostra apenas a tela de entrar.
- **Só o administrador cria os acessos** (área **Acessos** do painel). Ninguém consegue se cadastrar sozinho.
- Perfis:
  - **Visualizador**: vê o painel, as tabelas e o histórico. Não altera nada.
  - **Editor**: também registra **entrada** e **saída** (a saída não pode passar do saldo), altera o **mínimo**, cadastra itens e equipamentos e edita o inventário e os extintores em área.
  - **Administrador**: tudo, mais criar acessos, mudar perfis e desativar quem não deve mais entrar.
- **Data da entrada/saída** informada no lançamento (padrão: hoje; não aceita data futura). O sistema também guarda quando foi lançado.
- **Identificação obrigatória** em cada movimentação: na entrada, a origem / nº da NF ou requisição; na saída, o destino / motivo.
- **Evidências**: fotos ou PDF anexados na entrada/saída (ou depois, em **Detalhes**). Ficam guardados no próprio Firestore (coleção `evidencias`), sem precisar do Storage/plano Blaze: fotos são reduzidas automaticamente (~até 500 KB) e PDF tem limite de 700 KB.
- Aba **Movimentações**: gráfico e lista do que **entrou** e do que **saiu** no mês escolhido, com identificação, quem registrou e evidências.
- Cada pessoa pode trocar **somente a própria senha** em **Trocar minha senha** (pede a senha atual). Ninguém, nem o administrador, troca a senha de outra pessoa pelo painel.
- Tudo atualiza na hora para quem estiver com o painel aberto.

## Arquivos

| Arquivo | O que é |
|---|---|
| `index.html` | O painel (GitHub Pages). |
| `firestore.rules` | Regras de segurança do Firestore: só quem tem acesso ativo lê; administrador e editor gravam; só o administrador cria acessos. |
| `dados-iniciais.json` | Dados da planilha de 26/11/2026, usados uma única vez para preencher o banco. |
| `Inventarios_dos_bombeiros.xlsx` | Planilha original, com o alerta de mínimo na aba Estoque. |

## Configuração no Firebase (uma vez só)

No [console do Firebase](https://console.firebase.google.com/), projeto **inventario-174c8**:

1. **Firestore Database → Regras**: apague o conteúdo, cole o arquivo `firestore.rules` inteiro e clique em **Publicar**.
2. **Authentication → Método de login**: ative **E-mail/senha** (o login por matrícula usa esse método por trás).
3. **Authentication → Configurações → Ações do usuário**: deixe **Ativar criação (inscrição)** **marcado**. É assim que o administrador cria os acessos pelo painel. Quem tentar se cadastrar por fora não ganha permissão nenhuma, porque as regras só liberam quem tem cadastro feito pelo administrador.
4. Abra o painel. Como ainda não existe administrador, aparece o botão **Criar administrador**: informe nome, matrícula e senha. Isso só pode ser feito **uma vez**.
5. Clique em **Importar dados da planilha** para preencher o banco.
6. Na área **Acessos**, use **+ Novo acesso** para criar a matrícula, a senha e o perfil (Visualizador, Editor ou Administrador) de cada pessoa.

### Senha esquecida

O painel não envia e-mail de recuperação. O administrador pode:
- desativar o acesso e criar outro com outra matrícula; ou
- em **Authentication → Usuários** no console, apagar o usuário `matricula@usuarios.inventario-174c8.firebaseapp.com` e criar de novo pelo painel com a mesma matrícula.

## Observações

- A `apiKey` que aparece no `index.html` é a identificação pública do app web do Firebase. Ela não é uma senha: quem protege os dados são as regras do `firestore.rules`.
- O histórico de movimentações não pode ser alterado nem apagado pelo painel.
