## TEMPLATES T4U
### *Por Antonio Ramírez Santander*

> Los templates son archivos de texto con 
> extensión .tpl, los cuales contienen código fuente de un lenguaje de programación con
> una sintaxis especial, para incluir otros templates se usa la instrucción  **fill**, la 
> cual tiene la siguiente estructura y elementos:

```ml
{fill(TEMPLATE_NAME)with(PQL_INSTRUCTION_1|...|PQL_INSTRUCTION_n)
join(CONCATENATOR_TEXT)}
``` 
> La seción **fill** permite incrustar otro template:
* Donde **TEMPLATE_NAME** se refiere al nombre template.
> La sección **with** permite seleccionar propiedades mediante una o mas instrucciones PQL:
* Donde **PQL_INSTRUCTION** se refiere a una instrucción **[PQL](PQL)** válida.

> La sección **join** permite concatenar las propiedades con un texto: 
* Donde **CONCATENATOR_TEXT** se refiere a un texto de concatenación.
> La seción **model** permite incluir un modelo específico o dinámico si especial
>si es una propiedad objeto(modelo), mediante la palabra **current.type**

Los nombre y selección de los archivos se considera de la siguiente manera:

* **TEMPLATE_NAME.tpl**  es el template default para todas la propiedades.
* **po.TEMPLATE_NAME.tpl** es el template para las propiedades objeto.
* **ts.TEMPLATE_NAME.tpl** es el template para las propiedades descriptivas.
* **_SXXX.TEMPLATE_NAME.tpl** es el temlate para los texto de determinada longitud.
* **i.TEMPLATE_NAME.tpl** es el template para los enteros.
>Nota:aplican tambien prefijos s,ts,x,0.

## palabras reservadas para los templates.

> La palabras reservadas solo las llaves de reemplazo de la propiedades y tipos, a continuación
> se listan:

 Llave|Descripción
------|-----------
**{classname}**|Nombre de la clase
**{propertyname}**| Representa el nombre de la propiedad seleccionada.
**{type}** |Representa el tipo de la propiedad seleccionada.
**{propertyname.upper}**| Nombre de la propiedad en mayúsculas.
**{propertyname.lower}**| Nombre de la propiedad en minúsculas.
**{type.upper}**| Nombre del Tipo de Dato en mayúsculas.
**{type.lower}**| Nombre del tipo de dato en minúsculas.
**{classname.plural}**| Nombre plural de la clase.
**{classname.plural.ui}**| Nombre plurak en la interfaz de usuario.
**{classname.ui}**| Nombre en la interfaz de usuario.
**{propertyname.ui}**| Nombre en la interfaz de usuario.
**{propertyname.ui.upper}**| Nombre en la interfaz de usuario en mayúsculas.
**{type.plural}**| Nombre del tipo en plural.
**{position}**| Posición numérica.
**{abcposition}**| Posición alfabética.
**{type.length}**| Longitud si es un string de longitud determinada.

## Template Defaults...
## Grupos de Propiedades...
## Tipos de Datos...
## Keys...