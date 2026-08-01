# Transformación de datos — Ventas legacy (Power Query)

## Contexto

El archivo `Ventas_export_legacy.xlsx` es una exportación de un sistema legacy con
20 columnas técnicas, 949 filas, datos de cliente y transacción mezclados, y varios
problemas de calidad típicos de un sistema sin controles de carga. Este documento
explica las transformaciones aplicadas en Power Query, en el orden en que se hicieron,
y la justificación técnica de cada decisión.

---

## 1. Diagnóstico inicial

Antes de transformar, se relevaron los problemas del dataset:

| Problema | Detalle |
|---|---|
| Filas vacías | 4 filas sin ningún dato cargado |
| Nombres técnicos | Columnas como `COD_OP`, `FLG_ACT`, `DTO_PCT` |
| Tipos incorrectos | Fechas y montos cargados como texto |
| Formato inconsistente | `canal_venta` con 9 variantes de mayúsculas/minúsculas para 3 valores reales |
| Nulos | 46 filas sin `total_venta`; 50 sin `descuento_pct`; 95 sin email; 166 sin teléfono |
| Duplicados | Filas repetidas de forma exacta |
| Estructura mezclada | Datos de cliente y de transacción en una sola tabla |

---

## 2. Transformaciones aplicadas, en orden

**1. Eliminación de filas vacías.** Se quitaron las 4 filas sin ningún dato cargado
(949 → 945 filas). Se hizo primero porque no aportan nada y simplifican los pasos
siguientes.

**2. Renombrado de columnas.** Se reemplazaron los nombres técnicos del sistema legacy
por nombres descriptivos en snake_case (ej. `COD_CLI` → `id_cliente`, `FLG_ACT` →
`cliente_activo`, `TOT_VTA` → `total_venta`). Se hizo antes de tocar el contenido
porque el nombre de una columna depende de qué representa, no de cómo estén escritos
sus valores.

**3. Corrección de tipos de dato.** Se ajustaron:
- `fecha_registro_cliente` y `fecha_venta` → tipo Fecha/Fecha-Hora (estaban como texto).
- `precio_unitario`, `descuento_pct`, `total_venta` → Número decimal.
- `cantidad` → Número entero.

Se prestó especial atención a `fecha_registro_cliente`, que venía en formato día/mes/año
(ej. `10/01/2021`), para evitar que Power Query la interpretara como mes/día/año y
invirtiera días y meses en las fechas donde ambos valores son ≤12.

**4. Normalización de `canal_venta`.** La columna tenía 9 variantes de escritura para
3 canales reales (`Sucursal`/`SUCURSAL`/`sucursal`, `Online`/`ONLINE`/`online`,
`Telefonico`/`TELEFONICO`/`telefonico`). Se aplicó una transformación de mayúsculas/
minúsculas consistente, dejando los 3 valores unificados. Sin esta corrección,
cualquier análisis por canal contaría 9 categorías en lugar de 3.

**5. Reconstrucción de `total_venta` faltante.** De las 46 filas con `total_venta` en
NULL, se verificó que la mayoría tenía los datos necesarios para recalcularlo con la
fórmula `cantidad × precio_unitario × (1 − descuento_pct)`. Se creó una columna
personalizada con ese cálculo y se combinó con el valor original mediante una columna
condicional: se conservó el `total_venta` original donde existía, y se usó el valor
calculado únicamente donde estaba en NULL. Esta decisión prioriza no pisar un dato
real por uno estimado. Solo 1 fila no pudo recalcularse por faltarle también el
`precio_unitario`; al no existir forma confiable de reconstruirla, se eliminó
(944 → 944 filas, -1). Las columnas de trabajo intermedias (`total_venta` original y
`total_venta_calculado`) se descartaron, dejando únicamente `total_venta_final`.

**6. Eliminación de duplicados.** Se quitaron las filas duplicadas de forma exacta,
dejando 899 filas. El número final de duplicados detectados en Power Query no
coincide exactamente con el conteo inicial sobre el archivo crudo, porque el criterio
de "duplicado" se aplicó **después** de recalcular `total_venta` — dos filas que antes
diferían solo en ese campo pueden haber quedado idénticas tras el recálculo.

**7. Separación en dos tablas.** Se identificaron las columnas propias del cliente
(datos que no cambian con cada compra) y las propias de la transacción (datos que sí
cambian en cada venta), y se separaron en dos tablas mediante referencias en Power
Query:

- **`Clientes`**: `id_cliente, nombre_cliente, email_cliente, telefono_cliente,
  ciudad_cliente, provincia_cliente, segmento_cliente, cliente_activo,
  fecha_registro_cliente`.
- **`Transacciones`**: `id_venta, id_cliente, fecha_venta, id_producto,
  nombre_producto, categoria_producto, cantidad, precio_unitario, descuento_pct,
  total_venta_final, moneda, canal_venta`.

El criterio de separación fue: si el dato describe **al cliente** y no cambia entre
una compra y otra (nombre, email, ciudad, segmento), va en `Clientes`. Si el dato
describe **la operación puntual** (qué se compró, cuánto, cuándo, por qué canal),
va en `Transacciones`. Esto es la misma lógica de normalización de un modelo
relacional: cada dato vive en una sola tabla, evitando redundancia. Como la tabla
`Clientes` se generó por referencia desde `Transacciones` (una fila por venta), fue
necesario aplicar un "Quitar duplicados" adicional por `id_cliente`, lo que redujo
la tabla de 899 a 119 filas: 119 clientes únicos, cada uno con una o más ventas
asociadas en `Transacciones`.

---

## 3. Por qué cada tipo de dato

- **Fecha / Fecha-Hora** para las columnas de fecha: habilita filtros temporales,
  cálculos de antigüedad y análisis por período en Power BI. Si quedaran como texto,
  ninguna de esas operaciones sería posible.
- **Decimal** para montos y porcentajes: precisión exacta para cálculos financieros,
  igual que `DECIMAL` en SQL frente a `FLOAT`.
- **Entero** para `cantidad`: no admite fracciones de unidad vendida.
- **Texto** para identificadores (`id_cliente`, `id_venta`, `id_producto`): aunque
  contienen números, no se operan matemáticamente con ellos, así que no corresponde
  un tipo numérico.

## 4. Cómo se resolvieron nulos y duplicados

- **Nulos en `total_venta`**: reconstruidos por cálculo donde fue posible (42 de 46
  casos); la única fila irreconstruible se eliminó por falta de dato base confiable.
- **Nulos en `email` y `teléfono`**: se dejaron como están. Son datos de contacto que
  pueden faltar legítimamente (no todos los clientes dejan los dos medios de
  contacto) y no afectan cálculos numéricos del análisis.
- **Nulos en `descuento_pct`**: no se tocaron explícitamente; al usarse en la fórmula
  de reconstrucción del total, se comportaron como 0% de descuento, lo cual es
  consistente con la interpretación de negocio ("sin descuento registrado").
- **Duplicados**: se eliminaron por coincidencia exacta de fila en `Transacciones`, y
  por `id_cliente` en `Clientes` (ya que esta tabla debe tener un cliente por fila).

## 5. Criterio de separación cliente / transacción

Se aplicó la misma pregunta usada en el modelado relacional del proyecto en SQL:
*¿este dato es fijo de la entidad, o cambia según el evento?* Los atributos del
cliente (nombre, contacto, ubicación, segmento) son fijos y se repiten en cada una
de sus compras si se dejan en una sola tabla — por eso van en `Clientes`. Los datos
de cada operación (producto, cantidad, precio, canal, fecha) cambian venta a venta —
por eso van en `Transacciones`, conectada a `Clientes` por `id_cliente`.
