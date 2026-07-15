# Checklist para Compartilhamento de Código (Níveis 3, 4 e 5)

Use este checklist antes de colocar qualquer código em `codigo-compartilhavel/`.

## 1. Nível do compartilhamento

- [ ] **Nível 3 — Parcial:** vou compartilhar apenas um trecho (snippet, função, componente,
      template, exemplo, padrão, configuração genérica).
- [ ] **Nível 4 — Sanitizado:** vou compartilhar uma versão maior do código, adaptada especificamente
      para remover tudo que é sensível.
- [ ] **Nível 5 — Reutilizável:** o código foi preparado para outra equipe conseguir instalar/adaptar
      sozinha, com documentação de instalação e dependências.

## 2. Checklist de sanitização (obrigatório para os três níveis)

Confira se o código **não contém**:

- [ ] Senhas e credenciais
- [ ] Tokens e chaves de API
- [ ] Certificados e chaves privadas
- [ ] Arquivos `.env`
- [ ] Dados pessoais
- [ ] Dados de clientes
- [ ] Hosts internos, IPs e endpoints restritos
- [ ] Dumps ou amostras de banco de dados
- [ ] Logs sensíveis
- [ ] Regras de negócio confidenciais

Substitua o que for necessário por placeholders, dados fictícios ou configurações genéricas.

## 3. Estrutura sugerida da pasta

```
codigo-compartilhavel/
└── nome-da-solucao/
    ├── README.md          → o que é, como instalar/adaptar, dependências, responsável
    └── (código sanitizado)
```

## 4. Publicação

Abra um Merge Request para `main` com a pasta pronta. Um mantenedor revisa antes de aprovar —
esta é a única etapa do HubEng em que a revisão acontece antes da publicação, exatamente porque
é código de verdade.
