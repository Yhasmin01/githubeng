# Segurança e Privacidade no HubEng

> **Regra de ouro:** o repositório original de uma solução nunca deve ser simplesmente copiado
> para o HubEng sem revisão. Publique apenas uma versão revisada.

## Checklist de publicação

Antes de publicar texto, imagem, arquivo ou código, confira se você removeu:

- [ ] Senhas e credenciais
- [ ] Tokens e chaves de API
- [ ] Certificados e chaves privadas
- [ ] Arquivos `.env`
- [ ] Dados pessoais (CPF, e-mail pessoal, telefone, etc.)
- [ ] Dados de clientes
- [ ] Hosts internos, IPs e endpoints restritos
- [ ] Dumps ou amostras de banco de dados
- [ ] Logs com informação sensível
- [ ] Regras de negócio confidenciais

Quando necessário, substitua por: placeholders (`SUA_CHAVE_AQUI`), dados fictícios ou exemplos
genéricos.

## Na dúvida

Catalogue sem código (nível *Catalogada* ou *Conhecimento disponível*). A decisão de compartilhar
código pode vir depois, numa conversa direta com quem demonstrar interesse.

## Responsabilidade dos mantenedores

Os mantenedores acompanham periodicamente o histórico de alterações da Wiki e podem reverter ou
sinalizar publicações que contenham informação sensível. Isso não substitui o cuidado de quem publica.
