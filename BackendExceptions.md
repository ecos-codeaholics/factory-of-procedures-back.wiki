(Muchachos, he pensando inicialmente en un modelo de errores como el siguiente)

# Custom Exceptions handlers. Proposal:

1. **NotExistsObjectIntegrityException**.error={objectName} con el valor {objectValue} no existe - **Ok**
2. **ReferenceIntegrityException**.error={objectName} con valor {objectValue} no se encuentra asociado(a) a {objectNameReference} con valor {objectValueReference}
3. **OwnedObjectConditionException**.error={objectName} con valor {objectValue} no se encuentra {evaluatedObjectValue}  - **Ok**
4. **OwnedBusinessConditionException**.error={objectName} con valor {objectValue} no se encuentro(a) asociada a {fieldNameValueList}
5. **AlreadyFulfilledBusinessConditionException**.error={objectName} con valor {objectValue} ya tiene un(a) {fieldNameValueList}
6. **MajorDateException**.error=La fecha ingresada ({targetDate}) no puede ser mayor a la {fieldName} ({sourceDate})
7. **MinorDateException**.error=La fecha ingresada ({targetDate}) no puede ser menor a la {fieldName} ({sourceDate})
8. **EqualDateException**.error=La fecha ingresada ({targetDate}) no puede ser igual a la {fieldName} ({sourceDate})
9. **MajorExceededAmountException**.error={fieldName} ({objectValue}) no puede ser mayor a {objectValueTarget} {fieldNameObjectNameTarget}
10. **MinorExceededAmountException**.error={fieldName} ({objectValue}) no puede ser menor a {objectValueTarget} {fieldNameObjectNameTarget}
11. **EqualExceededAmountException**.error={fieldName} ({objectValue}) no puede ser igual a {objectValueTarget} {fieldNameObjectNameTarget}
12. **NotEnoughAmountException**.error=El/La {objectName} ({objectFieldValue}) no tiene suficiente {fieldNameTarget}. (Valor Actual: {actualValue}, Valor comparado: {objectValueTarget})
13. **TotalSumAmountException**.error=La suma de los {fieldName} ({objectValues}) no coinciden con el valor total {objectValueTarget}
14. **OwBHasContidionException**.error={objectName} con valor {objectValue} posee {fieldNameValueList}.  - **Ok**
15. **OwOHasContidionException**.error={objectName} con valor {objectValue} se encuentra {evaluatedObjectValue}.  - **Ok**
16. **NotExistBusinessIntegrityException**.error={objectName} con el valor {objectValue} no tiene un(a) {evaluatedObjectName}.  - **Ok**
17. **OwOUnmatchedConditionException**.error={objectName} con valor {objectValue} para el {evaluatedFieldName}, valor actual {actualSourceValue} no coincide con el valor ingresado {expectedValues}
18. **OwBUnmatchedConditionException**.error={objectName} con valor {objectValue} para el {evaluatedFieldName}, valor actual {actualObjectValue} no coincide con {fieldNameValueList}
19. **ObjectValidationCheckedException**.error=La validación de los objetos de la capa de integracion falló. Verifique.  - **Ok**
20. **UnknownSystemException**.error=Excepción no controlada por el Sistema.  - **Ok**
30. **JVMException**.error=Excepción FATAL arrojada por la maquina virtual.
31. **ApplicationServerException**.error=Excepción lanzada por el Servidor de Aplicaciones.  
32. **DataBaseInteractionException**.error=Excepción lanzada por interacción con Frameworks de Datos.
33. **InputParameterException**.error=Error en los parámetros de entrada enviados al Framework.
34. **InputParameterException**.NotNullException.error=El campo {fieldName} no puede ser NULO. 
35. **BlankStringException**.error=El valor del atributo {fieldName} no puede ser vacio.
36. **FileGeneratorException**.error=Ocurrió una excepción al generar el archivo.
37. **AuthenticationException**.WrongUserOrPasswordException.error=El usuario o passwork ingresados son incorrectos.  - **Ok**
38. **AuthenticationException**.NullPasswordException.error=El password ingresado es nulo o vacio, por favor verifique.  - **Ok**
39. **ObjectValidationException**.error=La validación de los objetos de entrada a la transacción falló. Verifique.
40. **AuthorizationException**.FunctionalityAuthorizationException.error=El usuario no tiene permisos para la funcionalidad. FunctionalityId:[{functionality}]
41. **DataBaseInteractionException**.FactoryGeneratorException.error=El generator no encontro ninguna fabrica a crear.
42. **SourceConfigurationException**.OperationEntityException.error=Error encontrado al internar realizar la operación {operation} de un objeto en el archivo de configuración.
43. **SourceConfigurationException**.EntityNotExistException.error=El nombre de la coleccion  {entityName} no existe.
44. **SourceConfigurationException**.EntityNotExistException.EntityEmpty.error=No existe ninguna coleccion  registrada. 
45. **DataBaseInteractionException.NullArrayTypeException.error=El tipo del arreglo debe ser establecido con la anotación ArrayType desde el campo [{fieldName}].
46. **DataBaseInteractionException**.TypeNotSupportedException.default.error=El tipo de anotación no es soportado para el campo {fieldName}.
47. **DataBaseInteractionException**.TypeNotSupportedException.type1.error=El tipo [{type}] para el atributo [{fieldName}] no es soportado por un Array.
48. **NoResultException**.error=No se encontraron resultados  - **Ok**
