Arquitectura adoptada:
Monolito en capas basado en ABP Application (Layered): un único backend desplegable, un repositorio y un pipeline.
Descripción de las capas: 
La capa de Presentación emplea Angular, un framework que permite que la interfaz se divida en piezas reutilizables e independientes llamadas componentes (que combinan código, diseño y lógica) .
La capa Aplicación coordina los casos de uso vía los ApplicationService.
La capa Dominio incluye modelo y reglas, incluye el WarningEvaluationService.
La  capa Infraestructura resuelve persistencia a través de EntitiyFrameworkCore y HttpApi/Host expone la API REST
No se usan microservicios ni módulos desplegables independientes. 
Ventaja: menor complejidad para desarrollar, probar y desplegar durante la cursada.
Riesgo: acoplamiento interno si no se respetan los límites entre capas (por ejemplo, que Application termine con lógica de dominio, o que Domain conozca detalles de EF Core). 

En markdawn:
# Descripción de la Arquitectura adoptada
#### Arquitectura:
- Monolito en capas basado en ABP Application (Layered): un único backend desplegable, un repositorio y un pipeline.
#### Descripción de las capas:
  - La capa de **Presentación** emplea Angular, un framework que permite que la interfaz se divida en piezas reutilizables e independientes llamadas componentes (que combinan código, diseño y lógica).
  - La capa **Aplicación** coordina los casos de uso vía los ApplicationService.
  - La capa **Dominio** incluye modelo y reglas, incluye el WarningEvaluationService.
  - La  capa **Infraestructura** resuelve persistencia a través de EntitiyFrameworkCore y HttpApi/Host expone la API REST.
#### No se usan microservicios ni módulos desplegables independientes:
  * **Ventaja**: menor complejidad para desarrollar, probar y desplegar durante la cursada.
  * **Riesgo**: acoplamiento interno si no se respetan los límites entre capas (por ejemplo, que Application termine con lógica de dominio, o que Domain conozca detalles de EF Core).
