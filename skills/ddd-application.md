Para a camada de Aplicação em DDD:

- Utilizar **Use Cases** dedicados que orquestrem as operações de negócio e interajam com a camada de Domínio.
- Adotar o padrão **CQRS** (Command Query Responsibility Segregation) utilizando preferencialmente o pacote `@nestjs/cqrs`.
- Separar de maneira estrita:
  - **Commands:** Alteram estado no sistema. Devem instanciar a entidade do Domínio.
  - **Queries:** Recuperam estado. Podem realizar "bypasses" otimizados direto ao banco de dados (retornando DTOs/ViewModels), sem a necessidade de passar pelo modelo de domínio, visando performance.
