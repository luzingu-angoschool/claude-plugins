# AngoSchool Report para o Claude

Liga o Claude ao AngoSchool Report, para as direcções municipais e provinciais e os gabinetes de educação: escolas da jurisdição, agentes, estatística e processos. Entra-se com a conta do AngoSchool Report; o Claude vê e faz só o que essa conta pode.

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

- Conector `angoschool-report` (https://angoschool.com/mcp-claude/report/mcp): `quem_sou`, `listar_menus`, `abrir_menu`, `procurar_rotas`, `chamar_api`.
- Skill `trabalhar-no-angoschool-report` e o comando `/angoschool-report:inicio`.

Termos e privacidade: https://angoschool.com/termos/ · https://angoschool.com/privacidade/
