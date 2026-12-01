# Capítulo 6 — Business Services (resumen en español)

> Basado en *ABAP RESTful Application Programming Model*, 2ª ed. (Rheinwerk, 2025), capítulo 6.
> Resumen de estudio: conceptos explicados en español; los términos técnicos se mantienen en inglés porque así aparecen en ADT y en la documentación de SAP.
> Los fragmentos de código son ilustrativos (mínimos); el libro usa el escenario `/DMO/…Travel_U`, aquí se adaptan con prefijo Z al BO de gastos (`ZR_Expense`).

---

## Índice

1. [¿Qué es un business service?](#1-qué-es-un-business-service)
2. [Capa de proyección](#2-capa-de-proyección)
3. [Service definition](#3-service-definition)
4. [Service binding](#4-service-binding)
5. [Probar el servicio](#5-probar-el-servicio)
6. [Business object interfaces](#6-business-object-interfaces)
7. [Glosario inglés → español](#7-glosario-inglés--español)
8. [Preguntas de autoevaluación](#8-preguntas-de-autoevaluación)

---

## 1. ¿Qué es un business service?

En RAP, un **business service** es un servicio **RESTful u OData** que puede usar un consumidor (una app Fiori, otro sistema…). Se define publicando un **modelo de datos** y su **comportamiento**.

Consta de **dos piezas**:

| Pieza | Qué decide | Ejemplo |
|---|---|---|
| **Service definition** | **Qué** se expone: qué entidades CDS forman el servicio. | Gastos + posiciones |
| **Service binding** | **Cómo** se expone: protocolo (OData V2/V4…) y tipo (UI o Web API). | OData V4 – UI |

Al estar separadas, una misma service definition se puede publicar con **varios protocolos sin reimplementar nada**.

Muchas apps Fiori distintas (por tarea, por rol) se apoyan en la **misma base**: modelos de datos y de comportamiento reutilizables. Cada servicio es una "vista" de esa base.

### Las capas, de la tabla al servicio

Este es el único diagrama del resumen: muestra el apilamiento de objetos, que es lo que el capítulo explica.

```mermaid
flowchart BT
    T["Tabla BD<br/>zexpense_a"] --> I["CDS view entity + BDEF<br/>ZR_Expense<br/>(BO base: máximo de funciones)"]
    I --> P["Capa de proyección<br/>ZC_Expense + BDEF projection<br/>(subconjunto para un caso de uso)"]
    P --> SD["Service definition<br/>ZUI_EXPENSE<br/>(qué se expone)"]
    SD --> SB1["Service binding<br/>ZUI_EXPENSE_O4<br/>OData V4 – UI"]
    SD --> SB2["Service binding<br/>ZAPI_EXPENSE_O4<br/>OData V4 – Web API"]
```

> Equivalencia con el ABAP clásico: el BO base sería el "módulo de funciones completo"; la proyección, la "transacción concreta" que solo enseña lo que necesita ese usuario; la service definition + binding, lo que antes se hacía a mano en la SEGW.

---

## 2. Capa de proyección

**Proyectar** un BO es ofrecer un **subconjunto** de sus campos y de su comportamiento para un **caso de uso concreto** (un servicio concreto), con **alias** con sentido para ese caso.

### Por qué existe

- El **BO base** contiene el **máximo** de funciones posibles. La proyección no puede añadir más, solo restringir.
- La información **específica del servicio** va en la proyección, no en el modelo base: **anotaciones UI**, **ayudas de búsqueda**, cálculos, valores por defecto.
- El BO base puede evolucionar **sin afectar** a los servicios ya existentes → desarrollo robusto.
- El mismo BO puede servir a la vez una **UI Fiori** y una **Web API**: cada una con su proyección (p. ej. las anotaciones UI solo en la proyección del servicio UI).
- Permite **UIs por rol**: una proyección por rol.

La capa de proyección tiene **dos partes**: la **CDS projection view** y la **projection behavior definition** (que puede tener su propia implementación).

### 2.1 CDS projection view

Tipo especial de vista CDS (ya presentado en el cap. 2) que da un **subconjunto** de las entidades del modelo de datos.

| Se puede | No se puede |
|---|---|
| Elegir qué campos se publican | Añadir campos nuevos de otras vistas o tablas |
| Renombrar con **alias** | Superar lo que ofrece la vista base (es el "techo") |
| Añadir **elementos virtuales** (calculados en ABAP) | |
| Añadir **asociaciones nuevas** de **solo lectura** (p. ej. para mostrar gráficos en la UI) | |
| Poner **anotaciones UI** (aquí o en su metadata extension) | |

Los campos de entidades asociadas sí entran si llegan **a través de una asociación** de la vista base (p. ej. `_Customer.LastName`), porque ya forman parte del "techo".

```abap
define root view entity ZC_Expense
  provider contract transactional_query
  as projection on ZR_Expense
{
  key ExpenseUuid,
      @Consumption.valueHelpDefinition: [{ entity: { name: 'ZI_Employee', element: 'EmployeeId' } }]
      @ObjectModel.text.element: ['EmployeeName']
      @Search.defaultSearchElement: true
      EmployeeId,
      _Employee.Name as EmployeeName,
      ...
}
```

- `@Consumption.valueHelpDefinition` → ayuda de búsqueda en la UI.
- `@ObjectModel.text.element` → texto descriptivo junto al código.

> Apunte extra (no viene en este punto del libro): en strict mode, la proyección de un BO transaccional lleva `provider contract transactional_query`.

**Elementos virtuales — cuidado:** solo los resuelve el **orchestration framework** de RAP (el que procesa las peticiones OData). Por eso:
- **No** se calculan si se lee la vista desde SAP GUI o con un `SELECT`.
- **No** los resuelven los servicios **InA** → no llegan, por ejemplo, a una conexión en vivo de SAP Analytics Cloud.

### 2.2 Projection behavior definition

Behavior definition de tipo `projection` (mencionado en el cap. 3). Define el comportamiento **específico del servicio**, pero **solo puede reutilizar** lo que ya existe en la BDEF base.

Todo se publica con la palabra clave **`use`**:

| Qué se puede publicar con `use` | Ejemplo |
|---|---|
| ETags | `use etag` |
| Operaciones estándar | `use create; use update; use delete;` |
| Actions | `use action approve;` |
| Functions | `use function getTotal;` |
| Create-by-association | `use association _Item { create; }` |

```
projection;
strict ( 2 );

define behavior for ZC_Expense alias Expense
use etag
{
  use create;
  use update;
  use delete;
  use action approve;
  use association _Item { create; }
}
```

Reglas clave:
- **Lo que no se lista con `use`, no existe para el servicio.** Cada operación que el servicio deba ofrecer se tiene que listar.
- La proyección puede tener **behavior implementation propia** → permite **sobrescribir** comportamiento a nivel de proyección. El comportamiento completo sigue estando en la BDEF base (y su implementación).
- Las restricciones ya definidas en la base (**bloqueos, autorizaciones, feature control**) **no** se pueden anular en la proyección.

> Apunte extra: si el BO base es `with draft`, la proyección necesita además `use draft;` y publicar las draft actions (`use action Edit;`, `Activate`, `Discard`, `Resume`, `Prepare`).

---

## 3. Service definition

Describe **qué entidades CDS** se exponen para un business service concreto.

- Es **específica del consumidor** pero **independiente del protocolo**: no sabe si se publicará en OData V2, V4, etc.
- **Por sí sola no es un servicio consumible**: necesita un service binding.

```abap
@EndUserText.label: 'Service Definition para gestionar gastos'
define service ZUI_EXPENSE {
  expose ZC_Expense     as Expense;
  expose ZC_ExpenseItem as ExpenseItem;
}
```

- `expose … as …` → publica la entidad con un alias (será el nombre del **entity set** en OData).
- Se exponen la raíz **y** las hijas (las proyecciones de cada entidad del árbol).

---

## 4. Service binding

Objeto del repositorio ABAP que **une** una service definition con un **protocolo** cliente-servidor (p. ej. OData).

- Siempre se basa en **una service definition**.
- Sobre una misma service definition se pueden crear **varios bindings** (p. ej. V2 para UI y V4 para API).
- Separar protocolo de lógica de negocio: "con unos clics" un servicio OData V4 se publica también como V2.
- Se crea en ADT: clic derecho sobre la service definition → **New Service Binding** (el libro lo detalla en el cap. 10).

### 4.1 Tipo de binding: UI o Web API

| | **UI** | **Web API** |
|---|---|---|
| Para qué | Apps **Fiori elements** u otros clientes UI | Cualquier otro uso (integración, consumidor desconocido) |
| Incluye anotaciones UI y ayudas de búsqueda | ✅ | ❌ |
| Se puede extender | – | ✅ |
| Protocolos | OData, InA | OData, SQL |

### 4.2 Protocolos soportados

| Protocolo | Tipo | Desde | Notas |
|---|---|---|---|
| OData V2 | UI | S/4HANA 2020 | Fiori elements |
| OData V2 | Web API | S/4HANA 2020 | |
| OData V4 | UI | S/4HANA 2021 | Recomendado para Fiori elements nuevas |
| OData V4 | Web API | S/4HANA 2021 | |
| InA | UI | S/4HANA 2021 | Analítica (SAP Analytics Cloud en vivo) |
| SQL | Web API | S/4HANA 2021 | Acceso desde ABAP con ABAP SQL, no con OData. **Solo lectura** |

### 4.3 Versionado

- Un binding puede tener **varias versiones**: añadir otra service definition al binding crea una **versión nueva**.
- Cada versión se ve y se usa **como un servicio independiente** → la versión antigua se mantiene estable mientras se publica la nueva con cambios o ampliaciones.

### 4.4 Publicar

| Paso | Dónde | Efecto |
|---|---|---|
| **Publish** (publicación local) | Editor del service binding en ADT | Activa el servicio **solo en ese sistema** y genera la URL raíz. Es una función de **prueba** en desarrollo; otros sistemas no pueden consumirlo. |
| **Unpublish** + registro | `/IWFND/MAINT_SERVICE` (SAP Gateway) + orden de transporte | Necesario para llevar el servicio a calidad/producción (on-premise). |

En el editor, la sección **Service Version Details → Entity Set and Association** muestra los entity sets (p. ej. `Expense`) y las asociaciones que ofrece el servicio.

> Apunte extra: en **BTP ABAP Environment** (trial incluido) no hay transacciones SAP GUI; basta con **Publish** en ADT y el servicio se transporta con su paquete. El registro en `/IWFND/MAINT_SERVICE` es propio de on-premise.

---

## 5. Probar el servicio

### 5.1 SAP Gateway Client

URL del servicio (OData V2):

```
/sap/opu/odata/<nombre_service_binding>
```

> Apunte extra: en OData V4 la ruta es `/sap/opu/odata4/…`; lo más cómodo es copiarla del propio service binding.

Acceso:
- `/IWFND/MAINT_SERVICE` → botón **Filter**, buscar el servicio por el nombre del binding → **SAP Gateway Client**.
- O directamente `/IWFND/GW_CLIENT` pegando la URL copiada del service binding.

**Leer el `$metadata`** (botón *Add URI Option* → `$metadata` → *Execute*):
- Si el metadata se lee, el servicio arrancó bien.
- Es la **"descripción de interfaz"** del servicio OData: entidades, navegaciones y operaciones.
- Cada **action propia** aparece como **FunctionImport** (en V2).
- Las operaciones estándar aparecen como anotaciones (`sap-creatable`, `sap-updatable`, `sap-deletable`).

Ventajas del Gateway Client:
- Gestiona **ETags automáticamente**.
- En el mismo sistema, **sin preocuparse de la autenticación**.
- Interpreta el metadata → ofrece ayuda de entrada (p. ej. lista de entity sets).
- Sirve para **UI y Web API**.

### 5.2 Vista previa de Fiori Elements

- Botón **Preview** en el service binding, sobre un entity set → se abre en el navegador una app **List Report + Object Page**.
- **Sin programar nada**: se basa solo en las **anotaciones** y en el modelo OData.
- Pensada para **desarrollo**.
- **Solo para servicios UI.**

| | Gateway Client | Fiori Elements Preview |
|---|---|---|
| Tipo de servicio | UI y Web API | Solo UI |
| Qué se ve | Peticiones/respuestas OData en bruto | La app tal como la vería el usuario |
| Ideal para | Revisar `$metadata`, probar peticiones concretas | Validar anotaciones y flujo de la UI |

---

## 6. Business object interfaces

Una **business object interface** es una capa extra, **estable y publicable**, entre el BO RAP y su proyección de servicio. Técnicamente es una behavior definition de tipo **`interface`**.

- Se usa para **liberar** un BO hacia otros componentes de software o para extensiones con **contratos de estabilidad**.
- **No hace falta** si no se prevé acceso entre componentes.

### 6.1 Estructura

| Parte | Cómo se reconoce |
|---|---|
| **CDS projection view** | `provider contract transactional_interface`. Solo proyecta elementos y asociaciones de la entidad base (funcionalidad limitada). |
| **Behavior definition** | Tipo de implementación `interface`. |

```abap
@Metadata.ignorePropagatedAnnotations: true
define root view entity ZI_ExpenseTP
  provider contract transactional_interface
  as projection on ZR_Expense
{ ... }
```

```
interface;
define behavior for ZI_ExpenseTP alias Expense
{
  use create;
  use update;
  use action approve;
}
```

Características:
- **No tiene implementación de comportamiento ni runtime propio**: toda petición se **delega** al BO base y a su behavior implementation.
- Un BO puede tener **varias** interfaces (cardinalidad `[0..*]`), una por necesidad.
- Expone un **subconjunto** (campos, actions, validations…) "consolidado y preparado" para el consumidor.
- Se recomienda liberarla con contrato **C1** (uso interno del sistema) y opcionalmente **C0** (extensibilidad), con visibilidad **Use in Cloud Development**.
- Una vez liberada la interfaz, el BO de debajo **no** se puede consumir directamente: **siempre** a través de la interfaz.
- Las restricciones de estabilidad aplican **solo a la interfaz**: lo que únicamente existe en el BO base se puede seguir cambiando.
- `@Metadata.ignorePropagatedAnnotations: true` en la cabecera → los cambios de anotaciones del modelo base **no se propagan** hacia arriba. Las anotaciones que deban valer en capas superiores se ponen explícitamente en la projection view de encima.
- Las **extensiones** de una BDEF (cap. 7) se apoyan en una BO interface para acceder a la implementación del BO original.

> ⚠️ **Errata corregida:** el libro dice que "un BO RAP es un BO sin implementación de comportamiento". Lo correcto es que la que **no tiene implementación** es la **business object interface**; el BO base sí la tiene, y la interfaz le delega todo (como el propio libro explica párrafos después).

### 6.2 Cómo se consume

Para el consumidor da igual que sea una interfaz o un BO: se accede igual.

| Vía | Cómo |
|---|---|
| **EML** | Con las operaciones del cap. 4 (`READ ENTITIES`, `MODIFY ENTITIES`…) sobre la interfaz. |
| **Business service** | Se crea una capa de proyección **encima** de la interfaz y, sobre ella, service definition + binding (§3 y §4). |

### 6.3 Las BO interfaces como "nuevas BAPIs"

En **ABAP Cloud**, SAP ofrece **sucesores** de muchas BAPIs clásicas; normalmente son business object interfaces.

Ejemplo: `BAPI_MATERIAL_SAVEDATA` (crear/modificar maestro de materiales) → sucesor **`I_ProductTP_2`**.

**Cómo encontrar el sucesor de una BAPI:**

| Método | Pasos |
|---|---|
| **Propiedades de la BAPI** | Abrir la BAPI en ADT → pestaña **Properties** → **API State** → campo **Successors**. No siempre está informado. |
| **ABAP Repository Tree** | Clic derecho en el proyecto → *New › ABAP Repository Tree* → plantilla **Released Objects** → filtro `api:USE_IN_CLOUD_DEVELOPMENT type:BDEF` → *Finish*. Lista todas las BO interfaces liberadas para ABAP Cloud. |

**Documentación:** cada BO interface trae un **Knowledge Transfer Document (KTD)**, que se abre con el enlace **Open Documentation** en su behavior definition. Muestra:
- A la izquierda: la estructura (entidades, operaciones, actions, asociaciones).
- A la derecha: la descripción de cada elemento, con **ejemplos EML** (p. ej. cómo llamar al `update`) y las **autorizaciones** necesarias.

> Equivalencia con el ABAP clásico: donde antes se llamaba a `BAPI_MATERIAL_SAVEDATA` + `BAPI_TRANSACTION_COMMIT`, ahora se hace `MODIFY ENTITIES OF I_ProductTP_2 …` + `COMMIT ENTITIES`.

---

## 7. Glosario inglés → español

| Inglés | Español / significado |
|---|---|
| Business service | Servicio de negocio (servicio OData/REST publicado) |
| Projection layer | Capa de proyección (subconjunto del BO para un caso de uso) |
| CDS projection view | Vista CDS de proyección |
| Projection behavior definition | Definición de comportamiento de proyección (`use …`) |
| Virtual element | Elemento virtual (calculado en ABAP al servir OData) |
| Orchestration framework | Motor de RAP que procesa las peticiones del servicio |
| Service definition | Definición de servicio (qué se expone) |
| Service binding | Enlace de servicio (protocolo y tipo) |
| Binding type | Tipo de enlace (UI / Web API) |
| Entity set | Conjunto de entidades en OData (lo que se consulta) |
| Service metadata (`$metadata`) | Descripción de la interfaz del servicio OData |
| Function import | Operación propia en OData V2 (actions) |
| Local publish | Publicación local (solo pruebas en el sistema) |
| Business object interface | Interfaz estable de un BO (BDEF tipo `interface`) |
| Release contract C0 / C1 | Contrato de liberación: extensibilidad / uso interno del sistema |
| Successor | Objeto sucesor (p. ej. de una BAPI) |
| Knowledge Transfer Document (KTD) | Documentación integrada en ADT |

---

## 8. Preguntas de autoevaluación

1. ¿Qué decide la service definition y qué decide el service binding?
2. ¿Por qué las anotaciones UI se ponen en la proyección y no en el BO base?
3. ¿Se puede añadir a una CDS projection view un campo de una tabla que no está en la vista base? ¿Y un elemento virtual?
4. ¿Por qué un elemento virtual no aparece al leer la vista con un `SELECT` o desde SAP Analytics Cloud en vivo?
5. En una projection BDEF falta `use delete;`. ¿Qué pasa en el servicio?
6. ¿Puede una projection BDEF quitar una comprobación de autorización definida en el BO base?
7. ¿Para qué sirve versionar un service binding?
8. Se ha pulsado **Publish** en desarrollo. ¿Ya pueden consumir el servicio otros sistemas?
9. ¿Qué herramienta de prueba usarías para un servicio Web API? ¿Por qué no la otra?
10. ¿Dónde se ven las actions propias en el `$metadata` de OData V2?
11. ¿Qué dos piezas forman una business object interface y cómo se reconocen?
12. ¿Quién ejecuta la lógica cuando se llama a una BO interface?
13. ¿Para qué sirve `@Metadata.ignorePropagatedAnnotations: true` en una BO interface?
14. ¿Cómo se encuentra el sucesor de una BAPI si no aparece en sus propiedades?

<details>
<summary>Respuestas breves</summary>

1. Definition: **qué** entidades se exponen. Binding: **cómo** (protocolo y tipo UI/API).
2. Porque son específicas del servicio; así el BO base sirve a varios servicios (UI, API, roles) sin mezclarse.
3. No: la vista base es el máximo. Sí: los elementos virtuales están permitidos.
4. Porque solo los resuelve el orchestration framework de RAP, que no interviene en SAP GUI/`SELECT` ni en InA.
5. La operación de borrado no existe para ese servicio, aunque esté en el BO base.
6. No: bloqueos, autorizaciones y feature control de la base no se pueden anular.
7. Para mantener estable la versión antigua mientras se publica una nueva con cambios.
8. No: la publicación local es solo para pruebas en ese sistema; para otros sistemas hay que registrar y transportar.
9. SAP Gateway Client: la preview de Fiori elements solo funciona con servicios UI.
10. Como **FunctionImport**.
11. CDS projection view con `provider contract transactional_interface` + BDEF con tipo `interface`.
12. El BO base: la interfaz no tiene implementación propia y delega todo.
13. Para que los cambios de anotaciones del modelo base no se propaguen a las capas superiores.
14. Con un ABAP Repository Tree de *Released Objects* filtrado por `api:USE_IN_CLOUD_DEVELOPMENT type:BDEF`.

</details>
