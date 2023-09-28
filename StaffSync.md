# Seja bem-vindo ao StaffSync!

StaffSync trata-se de um programa de gerenciamento de funcionários e setores de uma empresa. Com ele, é possível administrar informações sobre os funcionários e os diferentes setores nos quais eles estão alocados. Essa área é fundamental para o funcionamento eficiente de qualquer empresa, visto que permite o acompanhamento e a organização, facilitando na tomada de decisões relacionadas a contratações, promoções, remunerações e alocação pessoal.
	Para isso, foi utilizado programação orientada a objetos, em que envolve a criação de classes e objetos que representam o funcionário, o setor e a empresa. Além disso, também é utilizado interfaces para deixar o código mais modular e seguro.

## Descrição das interfaces e suas funcionalidades

## <<Interface>> ISector

A interface 'ISector' define um conjunto de métodos que representam as funcionalidades básicas relacionadas a um setor no projeto. Essa interface estabelece um contrato abstrato que todas as classes que implementam o 'ISector' devem seguir. Ao utilizar essa abstração, é alcançado uma separação clara entre a definição da funcionalidade e sua implementação específica em diferentes classes de setores. Isso proporciona flexibilidade, permitindo a criação de várias implementações de setores e a capacidade de interagir com elas de maneira uniforme, usando os métodos definidos nessa interface. A tabela a seguir detalha os métodos definidos nela e suas respectivas descrições.

| Método                     | Descrição                                    |
|----------------------------|----------------------------------------------|
| +getId()                   | Obtém o ID do setor.                         |
| +setId(id: String)         | Define o ID do setor.                        |
| +getName()                 | Obtém o nome do setor.                       |
| +setName(name: String)     | Define o nome do setor.                      |
| +getEmployees()            | Obtém a lista de funcionários do setor.     |
| +setEmployees(employees: List<Employee>) | Define a lista de funcionários do setor. |
| +getDescription()           | Obtém a descrição do setor.                  |
| +setDescription(description: String) | Define a descrição do setor.           |

## <<Interface>> ISectorManager
A interface ISectorManager define um conjunto de métodos que representam a gestão e manipulação de setores no projeto. Essa interface estabelece um contrato abstrato para operações relacionadas a setores, incluindo a criação, remoção, atualização e recuperação de informações sobre eles. Além disso, ela fornece métodos para adicionar funcionários a um setor, verificar a existência de um setor com base em seu nome e obter um setor pelo seu ID. A utilização desta interface permite uma gestão flexível e consistente dos setores em nosso sistema. A tabela a seguir detalha os métodos definidos na interface ISectorManager e suas respectivas descrições.

| Método                                | Descrição                                                                                     |
|---------------------------------------|-----------------------------------------------------------------------------------------------|
| `createSector(String name, String description)` | Cria um novo setor com o nome e descrição fornecidos, retornando o setor criado.        |
| `removeSector(Sector sector)`          | Remove o setor especificado do sistema.                                                       |
| `getAllSectors()`                     | Obtém uma lista de todos os setores existentes no sistema.                                      |
| `updateSector(String id, String name, String description)` | Atualiza as informações de um setor com base em seu ID, nome e descrição, retornando o setor atualizado. |
| `addEmployeeToSector(Sector sector, Employee employee)` | Adiciona um funcionário a um setor específico.                                           |
| `sectorExists(String name)`            | Verifica se um setor com o nome especificado existe no sistema, retornando-o se existir.       |
| `getSectorById(String id)`             | Obtém um setor com base em seu ID.                                                              |


## <<Interface>> IEmployee

A interface 'IEmployee' segue uma abordagem semelhante à interface 'ISector' ao atuar como um contrato abstrato que estabelece um conjunto de métodos definindo funcionalidades associadas a um funcionário. Ambas as interfaces foram criadas para encapsular informações e funcionalidades específicas relacionadas a entidades dentro do contexto do seu sistema, sendo estas entidades, no caso, setores e funcionários. Segue abaixo a tabela com os métodos de tal interface e suas respectivas descrições:

| Método                | Descrição                                             |
|-----------------------|-------------------------------------------------------|
| `getId()`             | Obtém o ID do funcionário.                            |
| `setId(String id)`    | Define o ID do funcionário.                           |
| `getName()`           | Obtém o nome do funcionário.                          |
| `setName(String name)` | Define o nome do funcionário.                         |
| `getSector()`         | Obtém o setor ao qual o funcionário está atribuído.  |
| `setSector(Sector sector)` | Define o setor ao qual o funcionário está atribuído. |
| `getRole()`           | Obtém a função ou cargo do funcionário.               |
| `setRole(String role)` | Define a função ou cargo do funcionário.              |
| `getSalary()`         | Obtém o salário do funcionário.                       |
| `setSalary(float salary)` | Define o salário do funcionário.                      |

## <<Interface>> IEmployeeManager
A interface 'IEmployeeManager' desempenha um papel semelhante ao da interface 'ISectorManager', mas em relação à gestão e manipulação de funcionários no projeto. Assim como a ISectorManager lida com as operações relacionadas a setores, a IEmployeeManager se concentra nas operações relacionadas a funcionários. Ela estabelece um contrato abstrato que define um conjunto de métodos para criar, listar, atualizar e excluir funcionários, bem como obter informações específicas sobre funcionários por meio de seus IDs.

| Método                              | Descrição                                                                                     |
|-------------------------------------|-----------------------------------------------------------------------------------------------|
| `createEmployee(String name, Sector sector, String role, float salary)` | Cria um novo funcionário com as informações fornecidas (nome, setor, função e salário) e retorna o funcionário criado. |
| `getAllEmployees()`                 | Obtém uma lista de todos os funcionários cadastrados no sistema.                                 |
| `getEmployeeById(String id)`        | Obtém um funcionário com base em seu ID.                                                        |
| `deleteEmployee(Employee employee)` | Exclui o funcionário especificado do sistema.                                                   |
| `updateEmployee(String id, String name, Sector sector, String role, float salary)` | Atualiza as informações de um funcionário com base em seu ID, nome, setor, função e salário, e retorna o funcionário atualizado. |



## Descrição das classes


## Descrição dos métodos e atributos
### createEmployee

Esse método é utilizado para cadastrar um novo funcionário no sistema.

| Parâmetro  | Tipo    | Obrigatório | Descrição                              |
|------------|---------|-------------|----------------------------------------|
| `name`     | String  | Sim         | Nome do usuário                        |
| `sector`   | Sector  | Sim         | Objeto que representa o setor do funcionário|
| `role`     | String  | Sim         | Identificação do cargo                 |
| `salary`   | float   | Sim         | Indica o salário do funcionário        |


### listEmployee
Esse método serve para listar todos os funcionários da empresa.

| Propriedade  | Valor                                      |
|--------------|--------------------------------------------|
| Descrição    | Lista todos os funcionários cadastrados.   |
| Assinatura   | `public List<Employee> listEmployee()`     |
| Retorno      | Uma lista de objetos `Employee`.           |

### deleteEmployee
Esse método serve para excluir um usuário do sistema.

| Parâmetro  | Tipo    | Obrigatório | Descrição                              |
|------------|---------|-------------|----------------------------------------|
| `name`     | String  | Sim         | Nome do usuário que deverá ser excluído      |

### updateEmployee


