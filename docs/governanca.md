# Governança do HubEng

## Quem pode cadastrar

Qualquer pessoa das equipes da Diretoria com acesso ao projeto HubEng. Cadastrar uma solução nova
na Wiki é edição livre, sem aprovação prévia.

## Quem mantém

Um pequeno grupo de mantenedores (sugestão: 3 a 5 pessoas, rotativas), com papel de Maintainer no
projeto. Eles:

- acompanham o histórico de alterações da Wiki periodicamente (não em tempo real);
- ajudam a organizar páginas de índice à medida que o catálogo cresce;
- orientam quem não conhece Git a publicar sua primeira solução;
- revisam Merge Requests em `docs/`, `templates/` e `codigo-compartilhavel/`;
- identificam e corrigem publicações com dado sensível.

## O que os mantenedores não fazem

Não aprovam tecnicamente as soluções, não garantem qualidade, não homologam arquitetura e não dão
suporte oficial a nada catalogado.

## Regra de expectativa

> A presença de uma solução no HubEng significa apenas que ela foi documentada e está disponível
> para descoberta. Isso não representa aprovação arquitetural, homologação, garantia de segurança,
> suporte corporativo ou recomendação oficial.

## Governança por camada

| Camada | Nível de revisão |
|---|---|
| Catálogo (páginas de solução na Wiki) | Edição livre, revisão leve e reativa |
| `docs/` e `templates/` (regras gerais) | Merge Request obrigatório, branch `main` protegida |
| `codigo-compartilhavel/` (código de verdade) | Merge Request obrigatório, com checklist de segurança |
