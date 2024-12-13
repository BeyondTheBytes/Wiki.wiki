## Serviços e Plataformas
- Vercel - Web Hosting;
- Neon - Banco de Dados;
- AWS - CloudWatch (Logger), S3 e App Runner;

**Localização:** US East (N. Virginia) us-east-1 (muito mais em conta).

Se necessário de um servidor que fica ligado 100% do tempo, os servidores da Digital Ocean podem ser uma opção mais barata do que a AWS.

## Ações

#### Migrações e Backup - Banco de Dados
Quando você for rodar uma migração ou quiser fazer um backup momentâneo do banco de dados, você pode entrar na conta do Neon na branch `master` e clicar em `Create child branch` para criar um banco de dados com os mesmos dados e estrutura de tabelas que o banco anterior.