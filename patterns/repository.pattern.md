# Repository Pattern

Utilizado para acessar a persistência de dados. Protege os Services de conhecerem as ferramentas subjacentes (TypeORM, Prisma, Mongoose).

## Regras
- **Apenas leitura/escrita de dados:** O repositório não deve lançar exceções de negócios, ele apenas retorna dados ou falha em nível técnico.
- **Mappers (opcional, mas recomendado no DDD):** O Repositório converte a entidade do banco para a entidade de Domínio.

## Skeleton/Template

```typescript
import { Injectable } from '@nestjs/common';
import { InjectRepository } from '@nestjs/typeorm';
import { Repository } from 'typeorm';
import { ExampleEntity } from './entities/example.entity';

// Idealmente, esta classe deve implementar uma Interface definida no domínio (Ports & Adapters)
@Injectable()
export class ExampleRepository {
  constructor(
    @InjectRepository(ExampleEntity)
    private readonly ormRepository: Repository<ExampleEntity>,
  ) {}

  async save(data: Partial<ExampleEntity>): Promise<ExampleEntity> {
    const created = this.ormRepository.create(data);
    return this.ormRepository.save(created);
  }

  async findById(id: number): Promise<ExampleEntity | null> {
    return this.ormRepository.findOne({ where: { id } });
  }
}
```
