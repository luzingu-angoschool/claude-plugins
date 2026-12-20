# AngoSchool para o Claude

Liga o Claude ao AngoSchool, para as escolas: secretaria, área pedagógica, professores, finanças, alunos e encarregados. Entra-se com a conta do AngoSchool; o Claude vê e faz só o que essa conta pode.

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

- Conector `angoschool` (https://angoschool.com/mcp-claude/angoschool/mcp): `quem_sou`, `listar_menus`, `abrir_menu`, `procurar_rotas`, `chamar_api`.
- Skill `trabalhar-no-angoschool` e o comando `/angoschool:inicio`.

Termos e privacidade: https://angoschool.com/termos/ · https://angoschool.com/privacidade/
