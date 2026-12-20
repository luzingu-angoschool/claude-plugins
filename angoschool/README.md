# AngoSchool para o Claude

Liga o Claude ao AngoSchool, para as escolas: secretaria, área pedagógica, professores, finanças, alunos e encarregados. Entra-se com a conta do AngoSchool; o Claude vê e faz só o que essa conta pode.

Os dados dos alunos, muitos deles menores, vêm dos registos da própria escola e servem só para responder ao que a pessoa ligada pede ao Claude. Só os vê quem já tem acesso a eles no AngoSchool, com as permissões da sua conta.

## Instalar

- **Claude (claude.ai, Desktop, Cowork)**: Definições → Conectores → «Adicionar conector personalizado» com o endereço
  `https://angoschool.com/mcp-claude/angoschool/mcp`, ou instalar este plugin a partir do marketplace da Luzingu.
- **Claude Code**:

  ```
  /plugin install angoschool --marketplace luzingu-angoschool/claude-plugins
  ```

Na primeira utilização abre-se a página de entrada do AngoSchool: n.º interno, telefone ou e-mail e senha (e o código, se a conta
tiver a confirmação em dois passos). A senha não é guardada. Para retirar o acesso, desligue o conector nas definições do Claude.

## O que traz

- Conector `angoschool` (https://angoschool.com/mcp-claude/angoschool/mcp), com as ferramentas:
  - `quem_sou` — a conta ligada: nome, sistema, instituição e perfil.
  - `listar_menus` — as áreas e os menus que a conta pode abrir, já filtrados pelos acessos dela.
  - `abrir_menu` — as rotas da API que o ecrã de um menu usa e a documentação desse ecrã.
  - `ler_guia` — como o Sistema funciona num assunto (estatística, mapas, inquéritos…), escrito a partir do código.
  - `procurar_rotas` — procura, nas rotas que a conta pode chamar, por palavras do caminho ou da acção.
  - `consultar_api` — lê dados pela API (pedidos GET): listas, fichas, relatórios em PDF/Excel.
  - `gravar_api` — cria ou altera dados pela API (POST/PUT); o Claude pede confirmação antes. **Altera dados.**
  - `eliminar_api` — elimina registos pela API (DELETE); o Claude pede confirmação antes. **Altera dados.**
- Skill `trabalhar-no-angoschool` e o comando `/angoschool:inicio`.

## Exemplos de pedidos

- «Quantos alunos tem cada turma da 7.ª classe este ano?»
- «Tira-me a pauta do I trimestre da 10.ª A em PDF.»
- «Que alunos da 9.ª B têm propinas em atraso desde Outubro?»
- «Mostra o horário do professor Manuel Domingos.»

## O que corre, o que envia e para onde

O plugin não corre código no seu computador: traz texto (a skill e o comando) e o endereço do conector. As ferramentas
correm no servidor da Luzingu (`angoschool.com`) e falam só com a API do AngoSchool, com a sessão da pessoa ligada.
A senha não é guardada; fica um registo técnico de cada operação (quem, instituição, rota, resultado), sem o conteúdo,
durante 180 dias. Os pedidos e os dados que o Claude consulta passam pelos servidores da Anthropic.

Documentação: https://angoschool.com/mcp-claude/documentacao · Termos: https://angoschool.com/termos/ · Privacidade: https://angoschool.com/privacidade/
Suporte: tech@angoschool.com · +244 926 930 664
