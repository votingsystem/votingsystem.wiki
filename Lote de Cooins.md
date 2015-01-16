En una **transacción monetaria anónima** pueden emplearse uno o mas cooins para llegar a la cantidad deseada. 

La transacción se hace enviando al sistema un **lote de cooins**. El **lote de cooins** consiste en un archivo en formato JSON en el que se incluyen los datos de la transacción firmados por todos los cooins que se emplean en la misma. 

Si el valor de todos los cooins excede el valor total de la transacción, la transacción se acompaña de una solicitud de cooin para obtener el sobrante.

          {
          "cooins":[... Array con los documentos SMIME (codificados en Base64) firmados con los cooins ...]
          "csrCooin":{ ... CSR para obtener un cooin de valor igual al sobrante de la operación}
          }

## Lote de recibos de lote de cooins
Si la operación se completa correctamente el sistema responde con un recibo en el que figuran todos los datos de la transacción.