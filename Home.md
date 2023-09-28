# Seja bem-vindo ao StaffSync!

StaffSync trata-se de um programa de gerenciamento de funcionários e setores de uma empresa. Com ele, é possível administrar informações sobre os funcionários e os diferentes setores nos quais eles estão alocados. Essa área é fundamental para o funcionamento eficiente de qualquer empresa, visto que permite o acompanhamento e a organização, facilitando na tomada de decisões relacionadas a contratações, promoções, remunerações e alocação pessoal.
	Para isso, foi utilizado programação orientada a objetos, em que envolve a criação de classes e objetos que representam o funcionário, o setor e a empresa. Além disso, também é utilizado interfaces para deixar o código mais modular e seguro.

## Descrição das interfaces e suas funcionalidades

## <<Interface>> ISector

* Atributos

| Atributo     | Tipo       | Descrição                                      |
|--------------|------------|------------------------------------------------|
| -id          | int        | ID do setor.                                   |
| -name        | string     | Nome do setor.                                 |
| -description | string     | Descrição do setor.                            |
| -employees   | List\<Employee\> | Lista de funcionários associados ao setor. |

* Métodos

| Método                     | Descrição                                    |
|----------------------------|----------------------------------------------|
| +createSector(data: ISector) | Cria um novo setor com base nos dados fornecidos. |
| +listSector(sectorId: int)  | Lista informações sobre um setor com base em seu ID. |
| +deleteSector(sectorId: int) | Exclui um setor com base em seu ID. |
| +updateSector(sectorId: int) | Atualiza informações de um setor com base em seu ID. |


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


