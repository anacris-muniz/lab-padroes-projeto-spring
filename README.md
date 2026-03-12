# //Lab Padrões de Projeto com Spring 

## Descrição

Este projeto foi desenvolvido como parte do laboratório  de estudos **Explorando Padrões de Projeto na Prática com Java**.
O objetivo é demonstrar, na prática, a aplicação de alguns padrões de projeto utilizando o **Spring Boot**.

A aplicação expõe uma API REST que permite cadastrar clientes e consultar endereços a partir de um CEP utilizando a API pública ViaCEP.

## Tecnologias Utilizadas

* Java 21
* Spring Boot
* Spring Data JPA
* Spring Web
* OpenFeign
* H2 Database
* Maven

## Padrões de Projeto Aplicados

### Singleton

No Spring, os componentes gerenciados pelo container (@beans) são criados como **Singleton por padrão**, garantindo que exista apenas uma instância durante o ciclo de vida da aplicação.

### Strategy

Permite definir diferentes estratégias para executar uma mesma operação. No projeto, esse padrão é utilizado na camada de serviço para manipulação das regras relacionadas ao cliente.

### Repository

Responsável por abstrair o acesso aos dados, separando a lógica de persistência da lógica de negócio da aplicação.

### Facade

Fornece uma interface simplificada para interagir com serviços externos. Neste projeto, ele encapsula a comunicação com a API de CEP.

## Integração com API

A aplicação utiliza a API pública **ViaCEP** para buscar informações de endereço a partir de um CEP informado.

Exemplos de dados retornados:

* Logradouro
* Bairro
* Cidade
* Estado

## Banco de Dados

O projeto utiliza o **H2 Database** em memória para facilitar testes e execução local.

## Objetivo do Projeto

Demonstrar como padrões de projeto podem ser aplicados em aplicações Java utilizando o Spring, promovendo:

* organização do código
* separação de responsabilidades
* reutilização de componentes
* facilidade de manutenção 
