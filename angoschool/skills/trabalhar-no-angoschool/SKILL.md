---
name: trabalhar-no-angoschool
description: "Trabalhar no AngoSchool pelo conector — as escolas: secretaria, área pedagógica, professores, finanças, alunos e encarregados: consultar, lançar e corrigir dados, tirar listas e documentos. Use quando a pessoa pedir algo do AngoSchool ou de um dos seus menus."
---

# Trabalhar no AngoSchool

O conector `angoschool` liga o Claude à conta da pessoa no AngoSchool (as escolas: secretaria, área pedagógica, professores, finanças, alunos e encarregados).
Tudo o que se faz passa pela API do Sistema com a sessão dela: as permissões são as da conta.

## Antes de começar

1. `quem_sou` — quem está ligado e em que instituição.
2. `listar_menus` — o que esta conta pode usar. Se o assunto não está lá, a conta não tem acesso: diga-o.
3. `abrir_menu` com o «ecra» do menu — as rotas que o ecrã usa e a documentação dele.
4. `consultar_api` para ler (GET). Para gravar, `gravar_api` (POST/PUT) ou `eliminar_api` (DELETE) — só depois de dizer à pessoa o que vai mudar e ela confirmar.

## Regras

- A sessão trabalha numa escola e num ano lectivo de cada vez (quem_sou diz quais). Para mudar: POST /dashboard/trocar-escola ou /dashboard/trocar-ano; o conector passa a usar a sessão nova.
- Os trimestres são I, II e III; o «IV» das rotas é a classificação final.
- A maioria dos alunos é menor de idade: mostre só os dados que a pessoa pediu e não junte dados pessoais de vários alunos sem necessidade.
- Trabalha SEMPRE com a conta da pessoa ligada: só vê e faz o que ela pode no Sistema; a API recusa o resto (403). Nunca procure outra rota para contornar uma recusa.
- Fluxo: quem_sou → listar_menus (o que a conta pode usar) → abrir_menu (as rotas e a documentação do ecrã) → consultar_api para ler; gravar_api e eliminar_api só depois de a pessoa confirmar.
- Sem menu para o assunto: procurar_rotas. Responda em português, com acentuação.
- Uma recusa 422 traz a mensagem do Sistema: mostre-a como está e pergunte o que falta.
- Antes de qualquer escrita (POST/PUT/DELETE) diga à pessoa o que vai gravar, em quantos registos, e peça confirmação explícita. Escritas em lote: liste primeiro os registos afectados.
- Documentos (PDF, Excel) chegam como ligação de descarga válida 15 minutos: dê a ligação à pessoa.

## Se o conector pedir para entrar outra vez

A sessão do Sistema terminou ou foi retirada. A pessoa volta a ligar o conector nas definições do Claude.
