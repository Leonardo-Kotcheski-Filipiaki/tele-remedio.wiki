# Sistema de Entrega Gratuita de Remédios

## Introdução

O **Tele-Remédio** é uma plataforma digital desenvolvida para facilitar o acesso da população a medicamentos gratuitos distribuídos pelo Sistema Único de Saúde (SUS). O sistema busca automatizar e agilizar o processo de solicitação, aprovação e entrega domiciliar de medicamentos, atendendo principalmente pessoas com mobilidade reduzida, idosos ou residentes em áreas afastadas.

## Motivação

Atualmente, muitos cidadãos enfrentam dificuldades para retirar medicamentos gratuitos, seja por questões logísticas, de saúde ou falta de informação. Tais obstáculos podem levar à interrupção de tratamentos, agravamento de quadros clínicos e aumento da demanda nas unidades de saúde. Além disso, o controle manual pode gerar desperdício, fraudes e desorganização nos estoques públicos.

## Solução Proposta

O sistema possui diferentes perfis de acesso:

- **Cidadão (Usuário)**: realiza o cadastro, solicita medicamentos e acompanha o status do pedido.
- **Administrador (Servidor Público)**: aprova pedidos, controla estoques, gerencia usuários.
- **Entregador**: visualiza pedidos prontos e realiza as entregas.

## Funcionalidades

### Para o Cidadão

- Cadastro de informações pessoais.
- Solicitação de medicamentos.
- Acompanhamento do status dos pedidos.
- Histórico de solicitações anteriores.

### Para o Administrador

- Cadastro e gerenciamento de medicamentos.
- Validação de pedidos com base em receita e disponibilidade.
- Controle de estoque com alertas de escassez.
- Organização de entregas e rotas.
- Gerenciamento de usuários e permissões.

### Para o Entregador

- Acesso a pedidos aprovados.
- Visualização de rotas e dados do paciente para entrega.

## Arquitetura do Sistema

A aplicação foi documentada utilizando a abordagem **C4 Model**, composta por três níveis de detalhamento:

- **Nível 1 – Diagrama de Contexto**: Representa a interação dos perfis com o sistema como um todo.
- **Nível 2 – Diagrama de Container**: Mostra os principais contêineres da aplicação: backend (API REST), banco de dados e futura camada de frontend.
- **Nível 3 – Diagrama de Componente**: Detalha os componentes internos da API, como controllers, middlewares e modelos ORM.

> Os diagramas completos estão disponíveis na pasta `docs/` do projeto.

## Tecnologias Utilizadas

- **Backend**: Node.js com Express (API REST)
- **Banco de Dados**: MySQL
- **ORM**: Sequelize
- **Frontend**: Em desenvolvimento
- **Documentação de API**: Swagger/OpenAPI
- **Autenticação**: JWT

## Testes com Postman

Testes manuais foram realizados com o Postman para verificar endpoints críticos. Exemplos:

### Cadastro de Usuário

`POST localhost:3000/registro/usuario/:criador`

```json
{
  "nome": "Beatriz Souza",  
  "senha": "303030",
  "cpf": "518.762.901-53",
  "idade": 25,
  "data_nascimento": "1999-11-28",
  "telefone": "51987654321",
  "email": "bsouza@example.net",
  "endereco": {
    "logradouro": "Avenida das Acácias",
    "numero": "456",
    "bairro": "Jardim Primavera",
    "cidade": "Porto Alegre",
    "estado": "RS"
  }
}
```
### Cadastro de Administrador

`POST localhost:3000/register/administrator/:criador`

```json
{
  "nome": "Teste da silva",
  "senha": "09879079087",
  "cpf": "000.000.000-00",
  "email": "teste@gmail.com"
}
```

### Login de Usuário

`GET localhost:3000/login`

```json 
{
  "nome": "Beatriz Souza",
  "senha": "303030"
}
```

### Login de Administrador
`GET localhost:3000/login/administrador/interno`

```json
{
  "nome": "Leonardo Kotcheski Filipiaki",
  "senha": "15121512",
  "cpf": "03520089033"
}
```

### Registro de Item no Estoque
`POST localhost:3000/registro/item/:criador`

```json
{
  "nome_produto": "Paracetamol 500mg",
  "quantidade": 250,
  "listar": 0
}
```

### Alteração de Status de Usuário
`PATCH localhost:3000/alterar/status/:id/:tipo/:idRealizador`

```json
{
  "status": 0
}
```

### Como Executar o Projeto

- Clone o repositório com git clone.
- Instale as dependências com npm install.
- Inicie o servidor com npm start.
- Acesse via Postman ou futura interface frontend.

### Autores
- Bernardo dos Santos Brussius
- Leonardo Kotcheski Filipiaki