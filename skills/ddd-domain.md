Sempre que trabalhar com Domínio (DDD):

- As entidades de domínio devem ser 100% independentes do NestJS.
- Proibido o uso de decorators de banco de dados (ex: `@Entity`, `@Column` do TypeORM) ou do framework (ex: `@Injectable`) no modelo de domínio.
- Utilizar obrigatoriamente **Value Objects** para validação de conceitos internos de negócio (ex: Email, CPF, Preço) para encapsular a lógica.
- As entidades devem ser ricas (comportamento próprio) e nunca anêmicas (apenas getters e setters).
- A entidade deve proteger a sua própria invariante, sendo impossível deixá-la em um estado inválido.
