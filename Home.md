### Tabela do banco de dados
### Tabela estoque
`CREATE TABLE estoque (
  id int(11) PRIMARY KEY NOT NULL,
  numero int(11) NOT NULL,
  nome varchar(200) NOT NULL,
  categoria varchar(100) NOT NULL,
  quantidade int(11) NOT NULL,
  fornecedor varchar(100) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;`

### Tabela categoria
`CREATE TABLE categoria(
	id int AUTO_INCREMENT,
    categoria varchar(200) NOT null,
    PRIMARY KEY (id)
)`

### Tabela fornecedor

`CREATE TABLE fornecedor(
id int AUTO_INCREMENT,
fornecedor varchar(200) not null,
PRIMARY KEY (id) )`

### Tabela usuarios
`CREATE TABLE usuarios(
	id int AUTO_INCREMENT,
    nome varchar(200) NOT null,
    email varchar(200) NOT null,
    senha varchar(15) NOT null,
    acesso int(2) NOT null,
    status varchar(50),
    PRIMARY KEY (id)      
)`