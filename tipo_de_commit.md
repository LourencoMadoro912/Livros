# tipod de commit 

Tipos principais de commits

->feat → feature  
Usado quando você adiciona uma nova funcionalidade.
Ex.:
git commit -m "feat(entity): add Passenger entity with JPA mapping"


fix → bug fix  
Usado para corrigir erros ou falhas.
Ex.:
git commit -m "fix(dto): correct mapping between PassengerDTO and Passenger entity"


docs → documentation  
Alterações em README, comentários ou documentação.
Ex.:
git commit -m "docs: update README with microservices architecture"


style → code style  
Ajustes de formatação, indentação, sem alterar lógica.
Ex.:
git commit -m "style: format Passenger entity fields"


refactor → refactoring  
Reestruturação de código sem mudar comportamento.
Ex.:
git commit -m "refactor(entity): rename field document to documentNumber"


test → tests  
Adição ou alteração de testes.
Ex.:
git commit -m "test(reservas-service): add unit tests for booking creation"

chore → chores  
Tarefas auxiliares (configs, dependências, build).
Ex.:
git commit -m "chore: update Maven dependencies"
