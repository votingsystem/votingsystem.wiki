En una **transacción monetaria anónima** pueden emplearse uno o mas currencys para llegar a la cantidad deseada. 

La transacción se hace enviando al sistema un **lote de currencys**. El **lote de currencys** consiste en un archivo en formato JSON en el que se incluyen los datos de la transacción firmados por todos los currencys empleados en la misma. Ejemplo de datos firmados por un currency:

```json
{ 
"operation":"COOIN_SEND",
"paymentOption":"una de 'ANONYMOUS_SIGNED_TRANSACTION', 'CASH_SEND'",
"subject":"Asunto de la transacción",
"batchAmount":"1000",
"currencyCode":"EUR",
"toUserIBAN":"ES4678788989450000000002",
"tag":"WILDTAG",
"hashCertVS":"hash del currency",
"batchUUID":"UUID del batch"
}
```

Si el valor de la suma de todos los currencys excede el valor total de la transacción, el lote incluye una **solicitud de currency** para obtener el sobrante de la operación (de lo contrario el sobrante se ingresará en las cuentas del sistema).

```json
{
"currencys":["array de documentos SMIME codificados en Base64 y firmados con los currencys"],
"csrCurrency":"CSR para obtener un currency de valor igual al sobrante de la operación"}
}
```

## recibo de lote de currencys
Si la operación se completa correctamente el sistema responde con un recibo en el que figuran todos los datos de la transacción.