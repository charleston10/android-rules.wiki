# Documentação de arquitetura do projeto

## Camada de DI
Injecao de dependências Dagger

## Data
Camada responsável pela configuração de acesso de dados local ou remota

* Remote - comunicação de informação por meio de API
* Local - comunicação local de informação para acesso de dados locais como banco de dados

## Extensions
Prove extensores de funcionalidades de um determinado objeto ou referencia

## Features
Camada de todas funcionalidades do projeto onde cada uma funciona por si so, sem acoplamento e dependência de outras funcionalidades

Nessa camada temos as seguintes divisões

* **Base** - classes genéricas que prove funcionalidades para qualquer feature
* **Camada da feature** - ferramentas, classes e dependências dela mesma
    * **Data** - camada de disponibilizacao e acesso a dados
        * **Repositories** - acessa dados disponibilizado pela camada de disponibilizacao de dados
        * **Local** - disponibiliza dados locais como do banco de dados
        * **Remote** - camada de disponibilizacao de dados - faz o trajeto para realização de chamada
            * **Call / Response** - camada de represetancão de acesso
                * **Entities** - entidades de representação de informação remota
                    * **EntitieRequest** - representa entidade de chamada
                    * **EntitieResponse** - representa entidade de resposta
    * **Presentations** - camada de gerenciamento do que e apresentado ao usuário
        * **Activities** - telas
        * **Fragments** - fragmentos de telas
        * **Adapters** - adaptadores de conteúdos
        * **Routers** - gerenciamento de rotas
    * **ViewModel** - camada de interação com a view e processamento de regras de negócios (inversão de controle e desacoplamento)

## Ui
Componentes de UI reutilizáveis no projeto

## Utils 
Classes para analyze, configuracoes e abstract de coding

## Helpers 
classes para diminuir a complexidade de código

## Entities
Entidades de representação de dados locais para compartilhamento de dados no projeto
