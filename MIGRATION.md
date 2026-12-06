# Migración compatible

`users/{uid}/appData/main` no se modifica ni se reemplaza. Los módulos nuevos
usan documentos separados bajo `users/{uid}/business/{area}/records/{id}`.

Antes de preparar los trabajos aceptados, descargá el respaldo integral. La
acción crea trabajos con un identificador derivado del presupuesto, por lo que
se puede repetir sin duplicarlos. Las compras y anulaciones se ejecutan con
transacciones y nunca eliminan el historial.
