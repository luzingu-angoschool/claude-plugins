# AngoSchool Report para o Claude

Liga o Claude ao AngoSchool Report, para as direcções municipais e provinciais e os gabinetes de educação: escolas da jurisdição, agentes, estatística e processos. Entra-se com a conta do AngoSchool Report; o Claude vê e faz só o que essa conta pode.

Os dados de alunos, muitos deles menores, e de agentes vêm dos registos das escolas e das direcções, e servem só para responder ao que a pessoa ligada pede ao Claude. Só os vê quem já tem acesso a eles no AngoSchool Report, com as permissões da sua conta.

## Instalar

- **Claude (claude.ai, Desktop, Cowork)**: Definições → Conectores → «Adicionar conector personalizado» com o endereço
  `https://angoschool.com/mcp-claude/report/mcp`, ou instalar este plugin a partir do marketplace da Luzingu.
- **Claude Code**:

  ```
  /plugin install angoschool-report --marketplace luzingu-angoschool/claude-plugins
  ```

Na primeira utilização abre-se a página de entrada do AngoSchool Report: n.º de telefone e senha (e o código, se a conta
tiver a confirmação em dois passos). A senha não é guardada. Para retirar o acesso, desligue o conector nas definições do Claude.

## O que traz

- Conector `angoschool-report` (https://angoschool.com/mcp-claude/report/mcp), com as ferramentas:
  - `quem_sou` — a conta ligada: nome, sistema, instituição e perfil.
  - `listar_menus` — as áreas e os menus que a conta pode abrir, já filtrados pelos acessos dela.
  - `abrir_menu` — as rotas da API que o ecrã de um menu usa e a explicação desse ecrã.
  - `ler_guia` — como o Sistema funciona num assunto (estatística, mapas, inquéritos…), passo a passo.
  - `procurar_rotas` — procura, nas rotas que a conta pode chamar, por palavras do caminho ou da acção.
  - `consultar_api` — lê dados pela API: listas, fichas, estatística agrupada, relatórios em PDF/Excel.
  - `gravar_api` — cria ou altera dados pela API (POST/PUT); o Claude pede confirmação antes. **Altera dados.**
  - `eliminar_api` — elimina registos pela API (DELETE); o Claude pede confirmação antes. **Altera dados.**
- Skill `trabalhar-no-angoschool-report` e o comando `/angoschool-report:inicio`.

## Exemplos de pedidos

- «Quantas escolas públicas do município têm dados do ano lectivo em curso?»
- «Lista os processos que estão atrasados no meu departamento.»
- «Qual é o rácio aluno/professor das escolas da minha jurisdição?»
- «Quantos agentes estão próximos da idade de reforma?»
- «Compara a taxa de aprovação dos últimos anos lectivos.»
- «Que escolas declararam falta de professores e de que disciplinas?»

## O que corre, o que envia e para onde

O plugin não corre código no seu computador: traz texto (a skill e o comando) e o endereço do conector. As ferramentas
correm no servidor da Luzingu (`angoschool.com`) e falam só com a API do AngoSchool Report, com a sessão da pessoa ligada.
A senha não é guardada; fica um registo técnico de cada operação (quem, instituição, rota, resultado), sem o conteúdo,
durante 180 dias. Os pedidos e os dados que o Claude consulta passam pelos servidores da Anthropic.

Documentação: https://angoschool.com/mcp-claude/documentacao · Termos: https://angoschool.com/termos/ · Privacidade: https://angoschool.com/privacidade/
Suporte: tech@angoschool.com · +244 926 930 664
