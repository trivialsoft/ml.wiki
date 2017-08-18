## Definición del lenguaje PQL

Por: Antonio Ramírez Santander

* El lenguaje **PQL(Property Query Language)** es un lenguaje auxiliar 
de selección de propiedades de un modelo **ML**, el cual permite seleccionar ciertas propiedades de un modelo en una instruccion **fill** dentro de un **[T4U Template](T4UTemplate)**, a continuación se muestra las palabras claves que lo conforman.

|Instruccion|Utilidad
------------|--------
 anyproperty           |Selecciona cualquier propiedad
 anypropertybasic      |Selecciona solo las propiedades basicas
 anypropertyobject     |Selecciona solo las propiedades objeto
 anypropertydesc       |Selecciona solo las propiedades descriptivas   
 anypropertykey        |Selecciona solo las propiedades llave
 anypropertylist       |Selecciona solo las propiedades lista
 anypropertyrule       |Selecciona solo las propiedades regla
anypropertyaux        |Selecciona solo las propiedades auxiliares basicas
anypropertyobjectaux  |Selecciona solo las propiedades auxiliares objeto
anyproperty:i         |Selecciona solo las propiedades del tipo i
anyproperty:s         |Selecciona solo las propiedades del tipo s
anyproperty:t         |Selecciona solo las propiedades del tipo t
anyproperty:f         |Selecciona solo las propiedades del tipo f
anyproperty:d         |Selecciona solo las propiedades del tipo d
anyproperty:b         |Selecciona solo las propiedades del tipo b
anyproperty:*#        |Selecciona solo las propiedades del tipo *#
anyproperty:#*        |Selecciona solo las propiedades del tipo #*
anyproperty:SC        |Selecciona solo las propiedades del tipo CREATE
anyproperty:SR        |Selecciona solo las propiedades del tipo READ
anyproperty:SU        |Selecciona solo las propiedades del tipo UPDATE
anyproperty:SD        |Selecciona solo las propiedades del tipo DELETE
anyproperty:[OBJECTTYPE]  |Donde OBJECTTYPE es un Modelo Selecciona las propiedad de ese Tipo
anypropertyobject.first|Selecciona solo la primera propiedad objeto
anyproperty.last | Selecciona la ultima propiedad del modelo
+[PROPERTY_GROUP]|Selecciona un grupo de propiedades
+![PROPERTY_GROUP]|Excluye un grupo de propiedades
![PROPERTY_NAME]|Excluye explicitamente una propiedad
![QUERYKEY_NAME]|Excluye explicitamente por querykey