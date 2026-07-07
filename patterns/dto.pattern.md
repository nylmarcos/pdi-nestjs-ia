# DTO Pattern (Data Transfer Object)

Utilizados exclusivamente para tipagem e validação das entradas/saídas do Controller. Nunca devem possuir lógica ou comportamentos (métodos).

## Regras
- **Uso do class-validator:** Todas as propriedades expostas em métodos HTTP sensíveis (`POST`, `PUT`) devem ser devidamente decoradas para garantir a validação.
- **Integração com Swagger:** Utilize sempre `@ApiProperty()` nas propriedades para garantir a geração automática da documentação baseada nos DTOs.
- **Herança com @nestjs/swagger:** Para DTOs de Update (PATCH), prefira utilizar a função `PartialType` importada de `@nestjs/swagger` (e não do `@nestjs/mapped-types`) para herdar a documentação.

## Skeleton/Template

```typescript
import { ApiProperty, PartialType } from '@nestjs/swagger';
import { IsString, IsNotEmpty, IsInt, Min } from 'class-validator';

export class CreateExampleDto {
  @ApiProperty({ example: 'Nome Exemplo', description: 'O nome do recurso' })
  @IsString()
  @IsNotEmpty()
  name: string;

  @ApiProperty({ example: 10, minimum: 1 })
  @IsInt()
  @Min(1)
  quantity: number;
}

export class UpdateExampleDto extends PartialType(CreateExampleDto) {}
```
