Para a camada de Infraestrutura (Portas e Adaptadores):

- Utilizar o Padrão **Repository**. O contrato (Interface) do repositório pertence à camada de Domínio ou Aplicação, enquanto a implementação real com ORM (ex: TypeORM, Prisma) fica na Infraestrutura.
- Utilizar os recursos do Provider do NestJS (`useClass`, `useFactory`) no módulo para injetar a implementação concreta no construtor dos Use Cases de forma invisível.
- A implementação do repositório deve incluir **Mappers** encarregados de traduzir a Entidade de Domínio (Domain Entity) para a Entidade de Banco de Dados (Database/TypeORM Entity) e vice-versa. O resto do sistema não deve conhecer as tabelas do banco de dados.
