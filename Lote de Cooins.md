En una transacción monetaria anónima pueden emplearse uno o mas Cooins para llegar a la cantidad deseada. La transacción se hace intercambiando un **lote de Cooins**. El **lote de Cooins** consiste en un archivo en formato JSON en el que se incluyen los datos de la transacción firmados por todos los .

          {
          "cooins":[... Array con los documentos SMIME firmados con los Vickets ...]
          }

## Lote de recibos de Cooins
Para cada documento firmado con un Vicket procesado corréctamente, el sistema crea un recibo que consiste en el documento firmado con el Vicket al que se le añade la firma del sistema.
El **lote de recibos de Vickets** consiste en un archivo en formato JSON en el que figuran los recibos de todos los Vickets tratados correctamente al tratar un **lote de Vickets**. 

          {
          "vicketReceipts":[... Array con los documentos SMIME de recibos de Vickets ...]
          }
