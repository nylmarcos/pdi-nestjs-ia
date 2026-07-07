# Service Pattern

O Service é onde reside a lógica central e orquestração. Seus métodos não devem conhecer requisições HTTP (`req`, `res`).

## Regras
- **Single Responsibility Principle:** Mantenha os services focados em uma única responsabilidade/entidade.
- **Isolamento de Banco de Dados:** Injete Repositórios via construtor (Dependency Injection), nunca acesse a conexão do banco de dados diretamente sem um Repository intermediário.

## Skeleton/Template

```typescript
import { Injectable, NotFoundException } from '@nestjs/common';
import { CreateExampleDto } from './dto/create-example.dto';
import { ExampleRepository } from './example.repository';

@Injectable()
export class ExampleService {
  // O Repository é injetado, permitindo Mock em Testes Unitários
  constructor(private readonly repository: ExampleRepository) {}

  async create(createDto: CreateExampleDto) {
    // 1. Aplicar lógicas e formatações de negócio
    // 2. Chamar o repositório
    return this.repository.save(createDto);
  }

  async findOne(id: number) {
    const record = await this.repository.findById(id);
    if (!record) {
      throw new NotFoundException(`Exemplo com ID ${id} não encontrado`);
    }
    return record;
  }
}
```
