# Como Contribuir com o HubEng

## Cadastrar uma solução

Não exige Merge Request nem conhecimento de Git. Faça pela Wiki:

1. Copie `templates/nova-solucao.md`.
2. Preencha os campos obrigatórios.
3. Crie uma página nova na Wiki dentro de `Soluções/nome-da-sua-solucao` e cole o conteúdo.
4. Peça a um mantenedor para incluir a linha correspondente na tabela de "Explorar Soluções".

Antes de publicar, passe pelo checklist em `docs/seguranca.md`.

## Compartilhar código (Níveis 3, 4 e 5)

1. Copie `templates/compartilhamento-codigo.md` e siga o checklist de sanitização.
2. Crie uma pasta em `codigo-compartilhavel/nome-da-solucao/` com o código revisado e um `README.md`
   explicando como usar/adaptar.
3. Abra um Merge Request para `main`. Aqui sim a revisão é obrigatória — é a única forma de garantir
   que o checklist de segurança foi seguido antes de algo entrar como código compartilhável oficial.

## Propor mudanças nas regras do próprio HubEng

Alterações em `docs/` ou `templates/` (por exemplo, mudar o template padrão ou a taxonomia) também
passam por Merge Request para `main`, já que essas regras valem para todo mundo.

## Dúvidas

Fale com qualquer um dos mantenedores listados na página "Sobre o HubEng" da Wiki.
