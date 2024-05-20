Configurando para subir o projeto:

1. Realize o clone do repositório; `git clone https://github.com/fabioduarter/fiap_fase4.git`

2. Abra a parta `fiap_fase4/GerenciadorDeTarefas` e rode o comando `dotnet restore`

3. Crie um banco de dados em mysql em localhost com o `nome do banco = techchallenge, usuario=root e senha= 123456`

4. Rode o comando `dotnet ef database update`

5. Abra a pasta onde encontra-se o projeto do front = `GerenciadorDeTarefas.Front` e rode o comando `npm install`

6. Execute o comando `npm start`

7. Link do swagger para o backend http://localhost:5262

8. Link para abrir o projeto fontend quando estiver em execução : http://localhost:4200

9. Para execução dos testes, abra a pasta `GerenciadorDeTarefas.Test` e execute `dotnet test`

ps.: Se ocorre alguma falha na execução, deve-se verificar se a url do front que aponta para o backend está apontando para http ou https e confirmar as portas.