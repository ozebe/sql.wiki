# Gestão de recursos humanos

Nessa página você encontrará as informações necessárias para o gerenciamento de cadastros das tabelas.

Versão da documentação em conformidade com a versão 1.0.4 do módulo de recursos humanos

## Esquema atual das tabelas de RH
![RH_TABELAS](https://i.imgur.com/TCQx8Zx.png)

## Realizando os cadastros inicias
Os cadastros iniciais são necessários para os outros cadastros, no módulo de RH, são eles:
- rh_jornada_trabalho
- rh_pessoa_fisica
- rh_funcionario

### Cadastros opcionais mas essenciais em usos reais
- rh_dependente
- rh_funcionario_dependente
- rh_area_profissao
- rh_tipo_profissao
- rh_profissao

### Cadastro de escolaridade e situações escolares

*Exemplos escolaridade:*
- Ensino Fundamental (1° - 8° série)
- Ensino Médio (1° - 3° ano)
- Ensino superior
- Pós-graduação

*Exemplos de situações escolares*
- Completo
- Incompleto
- Cursando
### Cadastro de jornadas de trabalho

Para realizar o cadastro de um funcionário, é necessário ter uma jornada de trabalho especificada, desse modo é necessário ter pelo menos 1(um) cadastro na tabela rh_jornada_trabalho

*Exemplo de jornada de trabalho*

O cadastro pode ser feito da forma que será lido melhor, desse modo não há uma forma especifica, mas pode ser da seguinte forma:
8h as 12h, 13h as 17h seg a sex

*Exemplo em sql:*
```sql
INSERT INTO public.rh_jornada_trabalho
(descricao, criado)
VALUES
('8h as 12h, 13h as 17h seg a sex', CURRENT_TIMESTAMP);

```

