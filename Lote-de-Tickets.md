El **lote de Tickets** consiste en un archivo en formato JSON en el que figuran

          {
          "receptor":"Nombre del receptor del lote",
          "subject":"Asunto de la transacción",
          "IBAN":"Código IBAN asociado al receptor del lote",
          "currency":"Euro"
          "amount":"Importe total del lote"
          "tickets":Array con los documentos SMIME que representan los tickets
          }

## Recibo de lote de Tickets
El **recibo de lote de Tickets** consiste en un archivo en formato JSON en el que figuran los resultados del tratamiento de un **lote de tickets**. En el documento figuran

          {
          "receptor":"Nombre del receptor del lote",
          "subject":"Asunto de la transacción",
          "IBAN":"Código IBAN asociado al receptor del lote",
          "currency":"Euro"
          "amount":"Importe total del lote"
          "tickets":Array de recibos de Tickets)
          }
