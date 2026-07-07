Ao trabalhar com Efeitos Colaterais (Side-effects):

- Favorecer o uso de **Domain Events** (Eventos de Domínio) sempre que algo importante ocorrer dentro de um Agregado/Entidade.
- A Entidade não deve realizar chamadas externas, apenas registrar os eventos e retorná-los (ou emiti-los via event bus integrado).
- O sistema deve reagir a esses eventos utilizando Event Handlers (ex: do `@nestjs/cqrs` ou do `EventEmitter2`).
- As reações a eventos servem perfeitamente para disparar e-mails de confirmação, integrações com sistemas legados ou consolidação em bases de dados para read-models.
