# Controller Pattern

O Controller no NestJS é estritamente uma camada de "recepção e entrega".

## Regras
- **Sem lógica de negócio:** Não faça IFs complexos ou chame banco de dados aqui.
- **Retorno Limpo:** Devolva a chamada ao Service de imediato.
- **Decorators Completos:** Documente sempre as tags, operações, e respostas com os decorators do `@nestjs/swagger`.

## Skeleton/Template

```typescript
import { Controller, Get, Post, Body, Param, HttpCode, HttpStatus } from '@nestjs/common';
import { ApiTags, ApiOperation, ApiResponse, ApiParam, ApiBody } from '@nestjs/swagger';
import { ExampleService } from './example.service';
import { CreateExampleDto } from './dto/create-example.dto';

@ApiTags('Examples')
@Controller('examples')
export class ExampleController {
  constructor(private readonly exampleService: ExampleService) {}

  @Post()
  @HttpCode(HttpStatus.CREATED)
  @ApiOperation({ summary: 'Cria um novo exemplo' })
  @ApiBody({ type: CreateExampleDto })
  @ApiResponse({ status: 201, description: 'Criado com sucesso.' })
  create(@Body() createExampleDto: CreateExampleDto) {
    return this.exampleService.create(createExampleDto);
  }

  @Get(':id')
  @ApiOperation({ summary: 'Busca um exemplo por ID' })
  @ApiParam({ name: 'id', description: 'ID numérico' })
  @ApiResponse({ status: 200, description: 'Objeto encontrado.' })
  @ApiResponse({ status: 404, description: 'Não encontrado.' })
  findOne(@Param('id') id: string) {
    return this.exampleService.findOne(+id);
  }
}
```
