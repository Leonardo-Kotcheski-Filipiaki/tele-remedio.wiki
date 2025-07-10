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

### Cadastro de Usuário (Administrador)

`POST /registro/usuario?criador`

```json
{
  "nome": "Carlos Henrique Rocha",
  "senha": "senhaSegura123",
  "cpf": "702.394.041-80",
  "idade": 31,
  "data_nascimento": "1994-07-15",
  "telefone": "21998765432",
  "email": "carlos.rocha@email.com",
  "endereco": {
    "logradouro": "Rua das Palmeiras",
    "numero": "123",
    "bairro": "Centro",
    "cidade": "Rio de Janeiro",
    "estado": "RJ"
  }
}
```
### Cadastro de Administrador (Administrador)

`POST /register/administrator?criador`

```json
{
  "nome": "Sofia Almeida",
  "senha": "senhaSegura123",
  "cpf": "981.042.260-10",
  "email": "sofia.almeida@exemplo.com"
}
```

### Registro de Item no Estoque (Administrador)
`POST /registro/item?criador=`

```json
{
  "nome_produto": "Paracetamol 750mg",
  "quantidade": 90,
  "listar": 1
}
```

### Registro do pedido (Usuario)
`POST /registro/pedido?criador=`

```json
{
    "items":[
        {
            "id": 1,
            "qtd": 3
        },
        {
            "id": 2,
            "qtd": 2
        }
    ]
}
```

### Login de Usuário
`GET /login?nome=Carlos Henrique Rocha&senha=senhaSegura123`

### Login de Administrador
`GET /login/administrador/interno?nome=Sofia Almeida&senha=senhaSegura123&cpf=45698712355`

### Listar usuários (Administrador) | (tipo = 0 para Usuário, tipo = 1 para Administradores)
`GET /listar/usuarios/todos?tipo=`

### Gerar código JWTHash, uso para configuração de variáveis de ambiente, não utilizar e desabilitar pós primeiro uso.
`GET /gerarjwthash`

### Listar os itens com visualização aberta (Usuário)
`GET /listar/itens`

### Listar todos os itens (Administrador)
`GET /listar/itens/todos`

### Listar todos os itens (Usuário)
`GET /listar/pedidos?id=`

### Listar todos os pedidos (Administrador)
`GET /listar/pedidos/todos`

### Alteração de Status de Usuário (Administrador)
`PATCH localhost:3000/alterar/status?id=&tipo=&idRealizador=&status=`

### Alteração de exibição dos itens (Administrador)
`PATCH /alterar/listagem?id=&status=`

### Alteração de quantidade de itens (Administrador) | (tipo = 0 para adição ou tipo = 1 para subtração)
`PATCH /alterar/quantidade?id=&quant=&tipo=`

### Alteração de Status de Usuário (Administrador)
`PATCH /alterar/pedido?status=&id=&alterador=`

### Como Executar o Projeto

- Clone o repositório com git clone.
- Instale as dependências com npm install.
- Inicie o servidor com npm start.
- Acesse via Postman ou futura interface frontend.

### Autores
- Bernardo dos Santos Brussius
- Leonardo Kotcheski Filipiaki