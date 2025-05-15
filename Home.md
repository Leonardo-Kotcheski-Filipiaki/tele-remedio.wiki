Sistema de Entrega Gratuita de Remédios

# Introdução

A proposta deste sistema é desenvolver uma plataforma digital para facilitar o acesso da população a medicamentos gratuitos oferecidos por unidades públicas de saúde, como postos e farmácias populares. O objetivo principal é automatizar e agilizar o processo de solicitação, separação e entrega domiciliar de remédios, garantindo maior conforto aos pacientes, especialmente àqueles com mobilidade reduzida, idosos ou que vivem em regiões mais afastadas.

# Motivação

Atualmente, muitos cidadãos enfrentam dificuldades para obter medicamentos distribuídos gratuitamente pelo sistema público de saúde, seja por falta de mobilidade, tempo ou informação. Isso pode resultar no abandono de tratamentos, agravamento de doenças e sobrecarga nas unidades de saúde. Além disso, o controle manual da distribuição de remédios pode gerar problemas como desperdício, fraudes e desorganização.

# Solução Proposta

O sistema funcionará com duas interfaces principais: usuário (cidadão) e administrador (servidor da saúde). A plataforma permitirá o cadastro de usuários, solicitação de medicamentos, acompanhamento de pedidos e gerenciamento de estoques de forma integrada e automatizada.

# Funcionalidades

## Para o cidadão:

* Cadastro com dados pessoais.

* Solicitação de um ou mais medicamentos disponíveis.

* Acompanhamento em tempo real do status do pedido.

* Histórico de pedidos realizados.

## Para o administrador:

* Cadastro e atualização de medicamentos (nome, dosagem, quantidade, validade).

* Verificação e aprovação dos pedidos (validar receita, conferir estoque).

* Controle de estoque (entrada, saída, alerta de baixo estoque).

* Organização e acompanhamento das rotas de entrega.

* Gestão de usuários.

# Arquitetura do Sistema

Os diagramas C4 (Nível de Contexto, Nível de Container e Nível de Componente) podem ser encontrados no arquivo docs, dentro do projeto.

# Tecnologias Utilizadas

* Frontend: _Em desenvolvimento_

* Backend: API Rest com Node.js.

* Banco de Dados: MySQL.

# Testes com Postman

Os testes foram realizados utilizando o Postman para verificar as funcionalidades da API.

Endpoints Testados

### Cadastro de Usuário: POST localhost:3000/registro/usuario/:criador

Body:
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
### Cadastro de Administrador: POST localhost:3000/register/administrator/:criador

Body:
```json
{
  "nome": "Leonardo Kotcheski Filipiaki",
  "senha": "15121512",
  "cpf": "035.200.890-33",
  "email": "leonardokofi@admremedio.com"
}
```
### Login de Usuário: GET localhost:3000/login

Body:
```json
{
  "nome": "Beatriz Souza",
  "senha": "303030"
}
```
### Login de Administrador: GET localhost:3000/login/administrador/interno

Body:
```json
{
  "nome": "Leonardo Kotcheski Filipiaki",
  "senha": "15121512",
  "cpf": "03520089033"
}
```
### Registro de Item no Estoque: POST localhost:3000/registro/item/:criador

Body:
```json
{
  "nome_produto": "Paracetamol 500mg",
  "quantidade": 250,
  "listar": 0
}
```
### Alterar Status dos Usuários: PATCH localhost:3000/alterar/status/:id/:tipo/:idRealizador

Body:
```json
{
  "status": 0
}
```
# Como Executar o Projeto

1. Clone o repositório.

2. Instale as dependências com npm install.

3. Inicie o backend com npm start.

4. Acesse a aplicação via navegador ou dispositivo móvel.

# Contribuições

Contribuições são bem-vindas! Por favor, abra uma issue ou envie um pull request com melhorias ou correções.

# Autores

> Bernardo dos Santos Brussius

> Leonardo Kotcheski Filipiaki

# Licença

Este projeto está licenciado sob a Licença MIT.