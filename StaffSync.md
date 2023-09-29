# Seja bem-vindo ao StaffSync!

StaffSync trata-se de um programa de gerenciamento de funcionários e setores de uma empresa. Com ele, é possível administrar informações sobre os funcionários e os diferentes setores nos quais eles estão alocados. Essa área é fundamental para o funcionamento eficiente de qualquer empresa, visto que permite o acompanhamento e a organização, facilitando na tomada de decisões relacionadas a contratações, promoções, remunerações e alocação pessoal.
	Para isso, foi utilizado programação orientada a objetos, em que envolve a criação de classes e objetos que representam o funcionário, o setor e a empresa. Além disso, também é utilizado interfaces para deixar o código mais modular e seguro.

## Descrição das interfaces e suas funcionalidades

## <<Interface>> ISector

A interface `ISector` define um conjunto de métodos que representam as funcionalidades básicas relacionadas a um setor no projeto. Essa interface estabelece um contrato abstrato que todas as classes que implementam o 'ISector' devem seguir. Ao utilizar essa abstração, é alcançado uma separação clara entre a definição da funcionalidade e sua implementação específica em diferentes classes de setores. Isso proporciona flexibilidade, permitindo a criação de várias implementações de setores e a capacidade de interagir com elas de maneira uniforme, usando os métodos definidos nessa interface. A tabela a seguir detalha os métodos definidos nela e suas respectivas descrições.

| Método                     | Descrição                                    |
|----------------------------|----------------------------------------------|
| `getId()`                   | Obtém o ID do setor.                         |
| `setId(id: String)`         | Define o ID do setor.                        |
| `getName()`                 | Obtém o nome do setor.                       |
| `setName(name: String)`     | Define o nome do setor.                      |
| `getEmployees()`            | Obtém a lista de funcionários do setor.     |
| `setEmployees(employees: List<Employee>)` | Define a lista de funcionários do setor. |
| `getDescription()`           | Obtém a descrição do setor.                  |
| `setDescription(description: String)` | Define a descrição do setor.           |

## <<Interface>> ISectorManager
A interface `ISectorManager` define um conjunto de métodos que representam a gestão e manipulação de setores no projeto. Essa interface estabelece um contrato abstrato para operações relacionadas a setores, incluindo a criação, remoção, atualização e recuperação de informações sobre eles. Além disso, ela fornece métodos para adicionar funcionários a um setor, verificar a existência de um setor com base em seu nome e obter um setor pelo seu ID. A utilização desta interface permite uma gestão flexível e consistente dos setores em nosso sistema. A tabela a seguir detalha os métodos definidos na interface ISectorManager e suas respectivas descrições.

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

A interface `IEmployee` segue uma abordagem semelhante à interface 'ISector' ao atuar como um contrato abstrato que estabelece um conjunto de métodos definindo funcionalidades associadas a um funcionário. Ambas as interfaces foram criadas para encapsular informações e funcionalidades específicas relacionadas a entidades dentro do contexto do seu sistema, sendo estas entidades, no caso, setores e funcionários. Segue abaixo a tabela com os métodos de tal interface e suas respectivas descrições:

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
A interface `IEmployeeManager` desempenha um papel semelhante ao da interface 'ISectorManager', mas em relação à gestão e manipulação de funcionários no projeto. Assim como a ISectorManager lida com as operações relacionadas a setores, a IEmployeeManager se concentra nas operações relacionadas a funcionários. Ela estabelece um contrato abstrato que define um conjunto de métodos para criar, listar, atualizar e excluir funcionários, bem como obter informações específicas sobre funcionários por meio de seus IDs.

| Método                              | Descrição                                                                                     |
|-------------------------------------|-----------------------------------------------------------------------------------------------|
| `createEmployee(String name, Sector sector, String role, float salary)` | Cria um novo funcionário com as informações fornecidas (nome, setor, função e salário) e retorna o funcionário criado. |
| `getAllEmployees()`                 | Obtém uma lista de todos os funcionários cadastrados no sistema.                                 |
| `getEmployeeById(String id)`        | Obtém um funcionário com base em seu ID.                                                        |
| `deleteEmployee(Employee employee)` | Exclui o funcionário especificado do sistema.                                                   |
| `updateEmployee(String id, String name, Sector sector, String role, float salary)` | Atualiza as informações de um funcionário com base em seu ID, nome, setor, função e salário, e retorna o funcionário atualizado. |



## Descrição das classes
### Sector
A classe `Sector` representa um setor no sistema, encapsulando informações essenciais, como ID, nome, descrição e uma lista de funcionários associados a esse setor. Ela implementa a interface ISector, o que garante que ela cumpra um conjunto padrão de métodos definidos na interface, como obtenção e configuração de informações do setor. Além disso, a classe Sector oferece funcionalidades adicionais, como adicionar funcionários ao setor. Segue abaixo a tabela com seus atributos e informações:

| Atributo    | Tipo          | Descrição                                          |
|-------------|---------------|----------------------------------------------------|
| `id`        | `String`      | ID único do setor.                                |
| `name`      | `String`      | Nome do setor.                                    |
| `employees` | `List<Employee>` | Lista de funcionários associados ao setor.       |
| `description` | `String`    | Descrição do setor.                               |

### SectorManager
A classe `SectorManager` atua como um gerenciador de setores em um sistema. Ela oferece funcionalidades para criar, listar, atualizar e remover setores, além de adicionar funcionários a setores específicos. Essa classe mantém uma lista de setores e implementa a interface `ISectorManager`, definindo métodos para interagir com os dados dos setores de forma eficiente.
| Método                                      | Descrição                                                                                     |
|---------------------------------------------|-----------------------------------------------------------------------------------------------|
| `createSector(String name, String description)` | Cria um novo setor com o nome e descrição fornecidos e o adiciona à lista de setores. Retorna o setor criado. |
| `removeSector(Sector sector)`                | Remove o setor especificado da lista de setores.                                           |
| `getAllSectors()`                           | Retorna uma lista de todos os setores cadastrados no sistema.                                |
| `updateSector(String id, String name, String description)` | Atualiza as informações de um setor com base em seu ID, nome e descrição. Retorna o setor atualizado. |
| `addEmployeeToSector(Sector sector, Employee employee)` | Adiciona um funcionário a um setor específico, se ainda não estiver associado a ele.     |
| `sectorExists(String name)`                  | Verifica se um setor com o nome especificado existe na lista de setores e o retorna, se existir.    |
| `getSectorById(String id)`                   | Obtém um setor com base em seu ID e o retorna.                                                |


### Employee
A classe `Employee` serve para armazenar informações sobre funcionários em um sistema, como nome, ID, setor, função e salário. Ela permite a representação e o gerenciamento de dados de funcionários, facilitando a organização e manipulação dessas informações no contexto do software.

| Atributo    | Tipo          | Descrição                                                |
|-------------|---------------|----------------------------------------------------------|
| `id`        | `String`      | ID único do funcionário.                                 |
| `name`      | `String`      | Nome do funcionário.                                     |
| `sector`    | `Sector`      | Setor ao qual o funcionário está atribuído.             |
| `role`      | `String`      | Função ou cargo do funcionário.                         |
| `salary`    | `float`       | Salário do funcionário.                                  |

### EmployeeManager
A classe `EmployeeManager` é responsável por gerenciar informações de funcionários em um sistema. Ela implementa a interface `IEmployeeManager`, que define métodos para criar, listar, atualizar e excluir funcionários, bem como obter informações específicas por meio de seus IDs. A classe mantém uma lista de funcionários e garante a integridade dos dados por meio de IDs exclusivos. Essa classe desempenha um papel crucial na gestão de recursos humanos, trabalhando em conjunto com a classe `Sector` e `SectorManager` para controlar funcionários e associá-los a setores específicos no sistema.
| Método                              | Descrição                                                                                     |
|-------------------------------------|-----------------------------------------------------------------------------------------------|
| `createEmployee(String name, Sector sector, String role, float salary)` | Cria um novo funcionário com as informações fornecidas (nome, setor, função e salário) e retorna o funcionário criado. |
| `getAllEmployees()`                 | Obtém uma lista de todos os funcionários cadastrados no sistema.                                 |
| `getEmployeeById(String id)`        | Obtém um funcionário com base em seu ID.                                                        |
| `deleteEmployee(Employee employee)` | Exclui o funcionário especificado do sistema.                                                   |
| `updateEmployee(String id, String name, Sector sector, String role, float salary)` | Atualiza as informações de um funcionário com base em seu ID, nome, setor, função e salário, e retorna o funcionário atualizado. |



## Descrição dos métodos e atributos

### Métodos para o setor
**createSector**:
O método createSector da classe SectorManager é responsável por criar um novo setor no sistema. Ele recebe como parâmetros o nome e a descrição do novo setor a ser criado. O método gera um ID único para o novo setor, verifica se já existe um setor com esse ID na lista de setores existentes e, se não houver duplicação, cria um novo setor com o ID gerado, o nome e a descrição fornecidos. O novo setor é então adicionado à lista de setores gerenciados pela classe e retornado como resultado da criação.
| Método                                       | Descrição                                                                                     |
|----------------------------------------------|-----------------------------------------------------------------------------------------------|
| `createSector(String name, String description)` | Cria um novo setor com o nome e descrição fornecidos, garantindo que o ID seja único. Retorna o setor criado. |

**listSector**:
O método listSector da classe SectorManager retorna uma lista contendo informações sobre um setor específico com base em seu ID. Ele permite a recuperação de detalhes específicos sobre um setor, como nome e descrição, usando o ID do setor como referência.

| Método                    | Descrição                                          |
|---------------------------|----------------------------------------------------|
| `listSector(int sectorId)` | Retorna informações sobre um setor com base em seu ID. |

**removeSector**:
O método removeSector da classe SectorManager permite a remoção de um setor específico da lista de setores do sistema. Ele recebe como parâmetro o setor que deve ser removido e, em seguida, remove-o da lista, efetivamente excluindo o setor do sistema.
| Método                            | Descrição                                          |
|-----------------------------------|----------------------------------------------------|
| `removeSector(Sector sector)`     | Remove o setor especificado da lista de setores no sistema. |

**updateSector**:
O método updateSector da classe SectorManager é responsável por atualizar as informações de um setor existente com base em seu ID. Ele recebe como parâmetros o ID do setor a ser atualizado, um novo nome e uma nova descrição para o setor. O método percorre a lista de setores gerenciados pela classe e procura pelo setor com o ID fornecido. Se o setor for encontrado, suas informações de nome e descrição são atualizadas com os novos valores fornecidos, e o setor atualizado é retornado como resultado da operação.
| Método                                              | Descrição                                                                                     |
|-----------------------------------------------------|-----------------------------------------------------------------------------------------------|
| `updateSector(String id, String name, String description)` | Atualiza as informações de um setor com base em seu ID, nome e descrição. Retorna o setor atualizado. |

**addEmployeeToSector**:
O método addEmployeeToSector da classe SectorManager permite adicionar um funcionário a um setor específico no sistema. Ele recebe como parâmetros o setor ao qual o funcionário será adicionado e o próprio funcionário a ser adicionado. O método verifica se tanto o setor quanto o funcionário são válidos (não nulos). Em seguida, ele verifica se o funcionário já pertence ao setor. Se o funcionário já estiver associado ao setor, uma exceção é lançada, indicando que o funcionário já faz parte do setor. Caso contrário, o funcionário é adicionado à lista de funcionários do setor.
| Método                                       | Descrição                                                                                     |
|----------------------------------------------|-----------------------------------------------------------------------------------------------|
| `addEmployeeToSector(Sector sector, Employee employee)` | Adiciona um funcionário a um setor específico, garantindo que o funcionário não esteja associado ao setor. |

**sectorExists**:

O método sectorExists da classe SectorManager verifica se um setor com um nome específico existe na lista de setores gerenciados pelo sistema. Ele recebe como parâmetro o nome do setor a ser verificado. O método percorre a lista de setores e compara o nome de cada setor com o nome fornecido como parâmetro. Se um setor com o nome correspondente for encontrado, ele é retornado como resultado. Caso nenhum setor corresponda ao nome fornecido, uma exceção é lançada para indicar que o setor não existe.
| Método                                  | Descrição                                                                                     |
|-----------------------------------------|-----------------------------------------------------------------------------------------------|
| `sectorExists(String name)`             | Verifica se um setor com o nome especificado existe na lista de setores. Retorna o setor se existir. |

**getSectorById**:
O método getSectorById da classe SectorManager permite a recuperação de um setor com base em seu ID único. Ele recebe como parâmetro o ID do setor a ser recuperado e, em seguida, percorre a lista de setores gerenciados pelo sistema. Se um setor com o ID correspondente for encontrado, ele é retornado como resultado. Caso nenhum setor com o ID especificado seja encontrado, uma exceção é lançada para indicar que o setor não existe.

| Método                               | Descrição                                                                                     |
|--------------------------------------|-----------------------------------------------------------------------------------------------|
| `getSectorById(String id)`           | Obtém um setor com base em seu ID único. Retorna o setor se encontrado.                       |

### Métodos para o funcionário

**createEmployee**:

Esse método é utilizado para cadastrar um novo funcionário no sistema.

| Parâmetro  | Tipo    | Obrigatório | Descrição                              |
|------------|---------|-------------|----------------------------------------|
| `name`     | String  | Sim         | Nome do usuário                        |
| `sector`   | Sector  | Sim         | Objeto que representa o setor do funcionário|
| `role`     | String  | Sim         | Identificação do cargo                 |
| `salary`   | float   | Sim         | Indica o salário do funcionário        |


**listEmployee**:
Esse método serve para listar todos os funcionários da empresa.

| Propriedade  | Valor                                      |
|--------------|--------------------------------------------|
| Descrição    | Lista todos os funcionários cadastrados.   |
| Assinatura   | `public List<Employee> listEmployee()`     |
| Retorno      | Uma lista de objetos `Employee`.           |

**deleteEmployee**:
Esse método serve para excluir um usuário do sistema. O usuário precisa digitar o ID do funcionário que ele quer remover.

| Método                             | Descrição                                                                                     |
|------------------------------------|-----------------------------------------------------------------------------------------------|
| `deleteEmployee(Employee employee)` | Remove o funcionário especificado da lista de funcionários.                                           |

**getEmployeeById**:
O método getEmployeeById da classe EmployeeManager permite a recuperação de um funcionário com base em seu ID único. Ele recebe como parâmetro o ID do funcionário a ser recuperado e, em seguida, percorre a lista de funcionários gerenciados pelo sistema. Se um funcionário com o ID correspondente for encontrado, ele é retornado como resultado. Caso nenhum funcionário com o ID especificado seja encontrado, uma exceção é lançada para indicar que o funcionário não foi encontrado.

| Método                                 | Descrição                                                                                     |
|----------------------------------------|-----------------------------------------------------------------------------------------------|
| `getEmployeeById(String id)`           | Obtém um funcionário com base em seu ID único. Retorna o funcionário se encontrado.           |


**updateEmployee**:
O método updateEmployee da classe EmployeeManager permite a atualização das informações de um funcionário existente no sistema com base em seu ID. Ele recebe como parâmetros o ID do funcionário, um novo nome, um novo setor, uma nova função (ou cargo) e um novo salário. O método percorre a lista de funcionários mantida pela classe e procura pelo funcionário com o ID fornecido. Se o funcionário for encontrado, suas informações são atualizadas com os novos valores de nome, função, salário e setor. Se o setor do funcionário for diferente do novo setor fornecido, a associação do funcionário ao setor também é atualizada. Por fim, o método retorna o funcionário atualizado.
| Atributo  | Tipo       | Descrição                                                                |
|-----------|------------|--------------------------------------------------------------------------|
| `id`      | `String`   | O ID único do funcionário a ser atualizado.                              |
| `name`    | `String`   | O novo nome a ser atribuído ao funcionário.                               |
| `sector`  | `Sector`   | O novo setor ao qual o funcionário será associado.                        |
| `role`    | `String`   | A nova função ou cargo a ser atribuído ao funcionário.                   |
| `salary`  | `float`    | O novo salário a ser atribuído ao funcionário.                            |


