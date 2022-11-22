# Plano de arquitetura
## Frameworks

Foram usados os frameworks nativos, oferecidos pela apple, segue a tabela:

| Caso                    |      Framework      |
|-------------------------|:-------------------:|
| Testes unitários        |       XCTest        |
| Construção de interface |       UIKit         |

## Serviços e API`s
### CloudKit
O backend como serviço oferecido pela apple é usado para armazenar dados em nuvem, no iCloud

### Keychain
É usado para persistir chaves de acesso, de maneira segura

### CoreData
O uso do core data tem o objetivo de armazenar localmente dados que não precisam ir para a nuvem

## Design Pattern Arquitetural: VIPER
<img width="714" alt="197085829-789447b5-14de-4b9a-8761-083099549ec9" src="https://user-images.githubusercontent.com/84297648/203438293-ea904096-62c2-4577-a8e5-cb63da269902.png">

por que VIPER? esse pattern arquitetural oferece um grande grau de desacoplamento e testabilidade, o que nos retorna uma imensa facilidade de manutenção de escalabilidade de código fonte

### Comunicação entre classes: Delegate (injeção de dependência e inversão de controle)

O padrão delegate, junto com a prática de injeção de dependência e inversão de controle, ajudou bastante no entendimento do código e também na testabilidade, praticamente tudo poderia ter um `mock`, `stub` ou `spy`, tornando o `sut` totalmente testável.
