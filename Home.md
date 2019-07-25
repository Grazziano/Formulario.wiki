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