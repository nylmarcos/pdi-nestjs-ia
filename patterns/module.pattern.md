# Module Pattern

Os Módulos são a espinha dorsal de organização do NestJS, agrupando controllers e providers, limitando escopo.

## Regras
- **Encapsulamento:** Providers (como Services) injetados dentro de um módulo são encapsulados. Se outro módulo precisar deles, eles devem ser colocados no array `exports`.
- **Imports Limpos:** Nunca importe módulos inteiros se você não precisa deles. Importe apenas o essencial.

## Skeleton/Template

```typescript
import { Module } from '@nestjs/common';
import { ExampleController } from './example.controller';
import { ExampleService } from './example.service';
import { ExampleRepository } from './example.repository';
// import { TypeOrmModule } from '@nestjs/typeorm';

@Module({
  // imports: [TypeOrmModule.forFeature([ExampleEntity])],
  controllers: [ExampleController],
  providers: [
    ExampleService,
    ExampleRepository,
    // Pode utilizar custom providers para DDD (ex: { provide: IExampleRepository, useClass: ExampleRepository })
  ],
  // Se outros módulos precisarem usar o ExampleService, ele deve ser exportado:
  exports: [ExampleService],
})
export class ExampleModule {}
```
