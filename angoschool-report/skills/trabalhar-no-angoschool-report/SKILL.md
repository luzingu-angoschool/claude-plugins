---
name: trabalhar-no-angoschool-report
description: "Trabalhar no AngoSchool Report pelo conector — as direcções municipais e provinciais e os gabinetes de educação: escolas da jurisdição, agentes, estatística e processos: consultar, lançar e corrigir dados, tirar listas e documentos. Use quando a pessoa pedir algo do AngoSchool Report ou de um dos seus menus."
---

# Trabalhar no AngoSchool Report

O conector `angoschool-report` liga o Claude à conta da pessoa no AngoSchool Report (as direcções municipais e provinciais e os gabinetes de educação: escolas da jurisdição, agentes, estatística e processos).
Tudo o que se faz passa pela API do Sistema com a sessão dela: as permissões são as da conta.

## Antes de começar

1. `quem_sou` — quem está ligado e em que instituição.
2. `listar_menus` — o que esta conta pode usar. Se o assunto não está lá, a conta não tem acesso: diga-o.
3. `abrir_menu` com o «ecra» do menu — as rotas que o ecrã usa e a documentação dele.
4. `consultar_api` para ler (GET). Para gravar, `gravar_api` (POST/PUT) ou `eliminar_api` (DELETE) — só depois de dizer à pessoa o que vai mudar e ela confirmar.

## Regras

- A sessão trabalha numa instituição (direcção municipal, provincial, gabinete ou escola) e vê as escolas da sua jurisdição. Para mudar: POST /report/dashboard/trocar-instituicao ou /report/dashboard/trocar-ano.
- Os números da estatística vêm do que as escolas lançam no AngoSchool; uma escola sem dados não é uma escola com zero alunos — diga-o.
- Dados de agentes (professores e funcionários) são pessoais: mostre só o que a pessoa pediu.
- Trabalha SEMPRE com a conta da pessoa ligada: só vê e faz o que ela pode no Sistema; a API recusa o resto (403). Nunca procure outra rota para contornar uma recusa.
- Fluxo: quem_sou → listar_menus (o que a conta pode usar) → abrir_menu (as rotas do ecrã e os guias que o explicam) → consultar_api para ler; gravar_api e eliminar_api só depois de a pessoa confirmar.
- Sem menu para o assunto: procurar_rotas (também procura os DOCUMENTOS: certificados, declarações, termos, boletins, pautas, mapas). Responda em português, com acentuação.
- Antes de trabalhar num assunto com guia (ler_guia sem tema dá a lista; abrir_menu indica o guia do ecrã), leia-o: estatística, mapas e inquéritos têm regras que as rotas sozinhas não dizem.
- Diga sempre à pessoa EM QUE MENU está o que ela pediu (área › menu), como o vê no Sistema: listar_menus dá os menus da conta com o que cada um faz, e procurar_rotas diz que menus usam cada rota e cada documento. Se o menu não está em listar_menus, a conta não tem acesso a ele: diga-o.
- Um documento em PDF/Excel pede-se com consultar_api: a rota do documento, consulta = {relatorioAVisualizar: <documento>, …os parâmetros que abrir_menu ou procurar_rotas indicam}; os valores (ids do aluno, do curso…) lêem-se antes pelas rotas do mesmo menu.
- Para CONTAR alunos de um ano use as listas e estatísticas do Sistema (alunos reconfirmados, estatística); não some entradas de matrícula — um aluno pode ter várias (outras classes ou cursos, anos anteriores).
- Uma recusa 422 traz a mensagem do Sistema: mostre-a como está e pergunte o que falta.
- Antes de qualquer escrita (POST/PUT/DELETE) diga à pessoa o que vai gravar, em quantos registos, e peça confirmação explícita. Escritas em lote: liste primeiro os registos afectados.
- Documentos (PDF, Excel) chegam como ligação de descarga válida 15 minutos: dê a ligação à pessoa.

## Se o conector pedir para entrar outra vez

A sessão do Sistema terminou ou foi retirada. A pessoa volta a ligar o conector nas definições do Claude.
