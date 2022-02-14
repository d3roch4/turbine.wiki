# Estrutura do projeto
Cada camada está em um subprojeto com sua própria estrutura de diretórios.
```
- turbine
|- domain 
|- application
|- infra
|- ui
|- parse-server
```
`domain`, `application` e `infra` são pacotes de bibliotecas de códigos escritas em Dart que são dependência de `ui`, este último é um projeto Flutter que gera um executável para desktop ou pacote de instalação para lojas de aplicativos. Já `parse-serve` são os arquivos do backend que será implementado usando parseplatform.