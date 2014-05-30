En una transacción monetaria puede emplearse uno o mas Vickets para llegar a la cantidad deseada. Si se emplea mas de un Vicket la transacción se hace intercambiando un lote de documentos firmados con esos Vickets.
El **lote de Vickets** consiste en un archivo en formato JSON en el que figuran todos los documentos firmados que componen la transacción.

          {
          "vickets":[... Array con los documentos SMIME firmados con los Vickets ...]
          }

## Lote de recibos de Vickets
Para cada documento firmado con un Vicket procesado corréctamente, el sistema crea un recibo que consiste en el documento firmado con el Vicket al que se le añade la firma del sistema.
El **lote de recibos de Vickets** consiste en un archivo en formato JSON en el que figuran los recibos de todos los Vickets tratados correctamente al tratar un **lote de Vickets**. En el documento figuran

          {
          "vicketReceipts":[... Array con los documentos SMIME de recibos de Vickets ...]
          }
