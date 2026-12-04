# Ejemplos de DotFoundry

Extensiones de ejemplo para [DotFoundry](https://github.com/Noruka/DotFoundry), hechas solo con el paquete
`DotFoundry.Sdk` de NuGet, como cualquier extensión.

| Carpeta | Qué enseña |
| --- | --- |
| `Acme.Customers` | La muestra didáctica: clientes y facturas de venta con relaciones, campos calculados y computed, consultas, acciones, widgets y Role Center, diagrama, comentarios en línea. |
| `Fabrikam.Vehicles` | Extensibilidad entre extensiones: extiende la tabla y las páginas de clientes de Acme, se suscribe a sus eventos y amplía su enumerado. |
| `Northwind.*` | Cinco apps SaaS completas (CRM, soporte, proyectos, reservas, suscripciones) que se apoyan unas en otras. |

Para empezar una extensión propia, usa la plantilla
([DotFoundry-extension-template](https://github.com/Noruka/DotFoundry-extension-template) o `dotnet dotfoundry new`), no
estos proyectos. La guía del SDK está en la [documentación de DotFoundry](https://github.com/Noruka/DotFoundry/tree/master/docs).

## Compilar e instalar

```bash
dotnet build -c Release        # deja el .nupkg de cada muestra en <muestra>/bin/Release
```

Sube el `.nupkg` en la página **Extensions** de tu entorno (`Ctrl+K` → Extensions), espera a que quede *Valid* e
instálalo. El orden importa: `northwind.crm` antes que `northwind.helpdesk` y `northwind.subscriptions`, y
`acme.customers` antes que `fabrikam.vehicles`. Cada empresa recibe sus datos de partida al instalarse.

La versión de DotFoundry contra la que se compilan los ejemplos es `DotFoundryVersion` en `Directory.Build.props`; tu
instancia tiene que ser de esa versión o de una compatible. Para probar contra paquetes de DotFoundry compilados en local,
descomenta la fuente `local` de `NuGet.Config` (o usa `dotnet build -p:RestoreAdditionalProjectSources=<carpeta>`).

Cuando dos páginas de extensiones distintas tienen el mismo caption, la dirección lleva la extensión delante: la lista
de contactos del CRM está en `/northwind-crm/contacts` porque `Acme.Customers` también tiene «Contacts».

## Las cinco apps

| Extensión | App | Depende de | Perfil (Role Center) |
| --- | --- | --- | --- |
| `northwind.crm` | CRM: cuentas con jerarquía, contactos, oportunidades por etapas (y su embudo en kanban), actividades, previsión de ventas | — | `NW SALES` |
| `northwind.helpdesk` | Soporte: tickets con SLA por nivel y prioridad, agentes, mensajes, monitor de SLA | `northwind.crm` | `NW SUPPORT` |
| `northwind.projects` | Proyectos: tareas con dependencias, diagrama de dependencias, tablero de tareas, plan en Gantt, partes de horas, carga por persona | — | `NW PROJECTS` |
| `northwind.bookings` | Reservas: recursos con horario y días laborables, servicios con duración y margen, disponibilidad, check-in, calendario por recurso | — | `NW FRONT DESK` |
| `northwind.subscriptions` | Suscripciones: catálogo de planes compartido, seats, descuentos, consumo medido, facturación periódica, MRR, pruebas gratuitas | `northwind.crm` | `NW BILLING` |

Flujos entre extensiones que validan la fase 3:

- **Oportunidad ganada → cliente → prueba gratuita**: la acción *Mark won* del CRM pasa la cuenta a cliente y publica
  el evento de integración `OpportunityWon`; Subscriptions lo escucha y abre una prueba en el plan más barato.
- **Ticket resuelto → actividad en el CRM**: Helpdesk publica `TicketResolved` y su propio suscriptor escribe una
  `Activity` en la tabla del CRM.
- **La ficha de cuenta la amplían dos extensiones**: Helpdesk le añade la extensión de tabla `AccountSupport` (nivel de
  soporte), el grupo *Support* justo detrás de *General* (`AddAfter`) y la parte de tickets delante de la de contactos
  (`AddBefore`), y la acción *New ticket*; Subscriptions, la parte de suscripciones y la acción *Start trial*. Las dos impiden borrar una cuenta con tickets abiertos o suscripciones vivas
  (`OnBeforeDelete` sobre la tabla de otra extensión).
- **Páginas compuestas** (25/11/2026): la lista de oportunidades del CRM pone debajo de la tabla una fila con las
  actividades de la oportunidad seleccionada y un resumen (`Content`, `Row`, `Span`) y las estadísticas de su cuenta en
  el panel izquierdo (`Start`); la ficha de cuenta tiene en el panel derecho los datos del contacto elegido en su
  subpágina de contactos (`FromPart`).

## Qué ejercita cada parte del SDK

| Capacidad | Dónde |
| --- | --- |
| Claves compuestas, de enumerado y autoincrementales | `SlaPolicy` (nivel + prioridad), `ResourceService`, `TaskDependency`; `Ticket`, `Booking`, `Subscription`… con `[AutoIncrement]` |
| Relaciones (con `OnDelete` SetNull y Cascade, autorrelación, entre extensiones, hacia tabla compartida) | `Account.ParentNo`, `UsageRecord.SubscriptionNo`, `Ticket.AccountNo`, `Subscription.PlanCode` |
| Relaciones con filtro y condicionales, renombrar registros (03/12/2026) | `Opportunity.ContactNo` (solo contactos de la cuenta, `FIELD(AccountNo)`), `Activity.RelatedNo` (cuenta u oportunidad abierta según *Related To*); la clave de una cuenta o una oportunidad se cambia en su ficha |
| Campos calculados Sum, Count, Exist, Average, Min, Max, Lookup con filtros de campo y constantes | `Account` (pipeline, ganado, media, última actividad), `Project` (progreso, horas), `Subscription` (facturado, pendiente, consumo sin facturar) |
| Tabla compartida entre empresas | `Plan` (`DataPerCompany = false`), sembrada por la instalación por entorno |
| `[Flags]`, insignias por `[Style]`, hora, estrellas, color, imagen, texto enriquecido, deslizador, contador, grupo de botones | `Resource.WorkingDays`, estados de todas las tablas, `Booking.StartTime`, `Account.Rating`, `Service` |
| Lista, ficha (Cards, FastTabs, Tabs), ListPart, FactBox, diagrama en capas y jerárquico | todas; `AccountHierarchy` (`Parent`), `TaskDependencyDiagram` (enlaces editables) |
| Calendario, kanban y Gantt | `BookingCalendar`, `OpportunityPipeline`, `TaskBoard` (con orden y límite), `ProjectGantt` (con dependencias) |
| Totales de lista, gráficos por periodo, indicadores comparados y páginas incrustadas (13/11/2026) | lista de oportunidades (`Total()` de importe y ponderado, media de probabilidad), oportunidades de una cuenta (`ShowCount()`), *Won by month* (`GroupBy(ClosedOn, DatePeriod.Month)`), *Won this month* con `Compare()`; `AccountCard` y `AccountHierarchy` incrustables con las acciones de API `embedLink` y `hierarchyLink` |
| Búsqueda, drill-down y lookup (03/12/2026) | En `Acme.Customers`: `Customer` con `LookupPage = typeof(CustomerList)` (la lista completa del lookup de la factura) y `SalesInvoice` con `DrillDownPage = typeof(SalesInvoiceList)` (lo que abren *Balance* e *Invoice Count*) |
| Consultas declarativas (03/12/2026) | En `Acme.Customers`: `CustomerSales` (clientes no bloqueados unidos a sus facturas, por año, con importe y número de facturas y un campo de filtro de fecha), su lista *Customer Sales* con drill-down a las facturas, el gráfico *Sales by year* del Role Center y la API `acme/sales/v1.0/customerSales` |
| Correo saliente (03/12/2026) | `CrmSetup.EmailAccount` (`[EmailAccountCode]`, grupo *Email* de *CRM Setup*) y la acción «Send welcome email» de `AccountCard`: encola un correo HTML con la cuenta como origen en el buzón elegido (o el por defecto) y apunta una actividad |
| Diálogos y triggers de página (03/12/2026) | *My Opportunities* (`IOnOpenPage`: filtro oculto por el comercial y *Closed = No* por defecto); `OpportunityCard`: `IOnNewRecord` (comercial y cierre a un mes), `IOnQueryClosePage` (pregunta si se sale sin importe), «…» del título (`AssistEdit` con `StrMenuAsync`), *Move to stage* (`StrMenuAsync<OpportunityStage>`), *Mark as won* que pregunta si no hay importe y *Compact view*/*Full view* con `[PageState]` y `Visible(nameof(IsFull))` ([diálogos y triggers](dialogos-triggers.md)) |
| Asistentes y diarios (03/12/2026) | CRM: el asistente *Set up CRM* (`CrmSetupWizard`, estado virtual `crm_setup_wizard`, pasos con `Validate`, uno opcional con `When`) desde la acción «Setup wizard» de *CRM Setup*; Projects 1.2: el diario *Time Journal* (`TimeJournal`, lotes `time_journal_batch` con «DEFAULT» creado al abrir, total de horas) cuya acción *Post* pasa las líneas a partes de horas y vacía el lote |
| Registro de cambios (20/11/2026) | `AccountCard` con `card.ChangeLog()`: el FactBox *Change Log* con los últimos cambios de la cuenta |
| Inserción en línea (`DelayedInsert`) | actividades, mensajes de ticket, servicios de un recurso, consumo, partes de horas, matriz de SLA; en ficha, la de cuenta del CRM (se numera e inserta al añadir el primer contacto o al salir) |
| Acciones de página en todas las áreas, con confirmación, destructivas, con servicios inyectados, asíncronas | p. ej. *Advance stage*, *Escalate*, *Free slots today* (`IAvailability`), *Run billing now* (`IJobScheduler`), *Mark paid* |
| Extensiones de tabla y de página | `AccountSupport`, `AccountCardSupport`, `AccountListSupport`, `AccountCardSubscriptions` |
| Suscriptores de tabla (antes/después de insertar, modificar, borrar, validar) y eventos de integración | `TicketEvents`, `TaskEvents`, `BookingEvents`, `SubscriptionEvents` |
| Instalación por entorno y por empresa, upgrade con etiquetas | los cinco `*Lifecycle` |
| Servicios propios (`IExtensionStartup`) y reloj del host (`TimeProvider`) | `IPipelineForecast`, `IWorkloadService`, `IAvailability`, `IBillingEngine` |
| Jobs recurrentes y bajo demanda | `sla-monitor`, `mark-no-shows`, `billing-run`; en Fabrikam, `add-daily-mileage` con reintentos (`MaxAttempts = 3`, 5 minutos) y el parámetro declarado `km` ([cola de trabajos](cola-trabajos.md), 03/12/2026) |
| Filtros: vistas, `[FlowFilter(Filter = …)]`, `[FlowFilterField]`, fechas relativas en widgets | vistas *Open*/*Overdue* de tareas, oportunidades y tickets; `Agent.OpenTickets`; `Project.DateFilter`; indicadores «vencidas» con `<t` |
| Conjuntos de permisos en código | diez, dos por app (completo y de lectura o de mostrador) |
| Role Centers con indicadores, listas, gráficos y enlaces | uno por perfil |


## Licencia

[MIT-0](LICENSE): copia lo que quieras sin condiciones.
