# MeConvida para o Claude

O [MeConvida](https://meconvida.app) reúne pessoas em eventos presenciais e
online, como peladas, vôlei, corridas, encontros e partidas online. Com este
plugin você usa o MeConvida direto na conversa com o Claude: encontra eventos
com vaga, vê data, local, preço e quantas vagas sobram, pede para participar,
acompanha as suas inscrições e cuida dos eventos que você organiza.

## O que dá para fazer

- Buscar eventos públicos por texto, categoria, data, preço e vagas.
- Ver os detalhes de um evento: descrição, data, local ou plataforma, preço,
  vagas e se o organizador aprova cada participante.
- Pedir para entrar em um evento e sair de um evento em que você está inscrito.
- Ver os eventos em que você está inscrito e os que você organiza.
- Cancelar um evento que você organiza, depois de ver quantas pessoas serão
  avisadas e quais estornos serão feitos.

Exemplos do que pedir:

- "Tem algum vôlei gratuito com vaga neste fim de semana?"
- "Quais eventos eu tenho nos próximos dias?"
- "Me mostra os eventos que eu organizo."

## Como usar

1. Instale o plugin MeConvida no Claude.
2. Na aba de conectores do plugin, conecte o MeConvida e entre com a sua conta.
   A tela de autorização mostra exatamente o que o Claude poderá fazer.
3. Peça o que precisa em linguagem natural.

Para desconectar, use **Aplicativos conectados** no seu perfil do MeConvida ou
remova o conector no Claude.

## O que o plugin contém

- `.mcp.json`: aponta para o servidor MCP remoto do MeConvida,
  `https://api.meconvida.app/mcp`. A conexão usa OAuth 2.1 com PKCE.
- `skills/eventos`: instruções para o Claude usar as ferramentas do MeConvida
  com segurança, como pedir confirmação antes de sair ou cancelar um evento.

O plugin não roda scripts, não instala dependências e não tem hooks.

## Dados e privacidade

- O plugin só conversa com `https://api.meconvida.app`. Nenhum dado é enviado
  a outro destino.
- O MeConvida recebe apenas os pedidos das ferramentas que o Claude chama, como
  os filtros de uma busca ou o evento em que você quer entrar. O MeConvida não
  lê o histórico das suas conversas, a memória do Claude nem os seus arquivos.
- O acesso vale só para a conta que você conectar, com as permissões que você
  aprovar. Entrar, sair ou cancelar só acontece quando você pede.
- Em eventos pagos, nenhum pagamento acontece dentro do Claude: você recebe um
  link e paga no site do MeConvida. A vaga só fica garantida depois do pagamento.
- O MeConvida não transfere dinheiro e não mostra dados pessoais de outros
  participantes.

Política de privacidade: https://meconvida.app/privacy
Termos de uso: https://meconvida.app/terms

## Suporte

https://meconvida.app/support ou support@meconvida.app

## In English

MeConvida helps people in Brazil find and join local and online events such as
pickup soccer, volleyball and runs. This plugin connects Claude to the
MeConvida remote MCP server (`https://api.meconvida.app/mcp`, OAuth 2.1 with
PKCE) and adds a skill that tells Claude how to search events, show details,
join or leave events, list the user's registrations and manage events the user
organizes. Write actions only run when the user asks. Paid events return a
payment link to the MeConvida website; no money moves inside Claude.

## Licença

MIT
