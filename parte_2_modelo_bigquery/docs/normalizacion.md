# Normalización del modelo

El modelo cumple 1NF, 2NF y 3NF.

## 1NF: valores atómicos y sin grupos repetidos

Cada columna guarda un único valor. Los productos de un pedido no se guardan como una lista en `ORDERS`, sino en `ORDER_ITEMS`, con una fila por producto.

## 2NF: sin dependencias parciales

Todas las tablas tienen una clave primaria simple (`ID`), así que ningún campo puede depender solo de una parte de ella.

En `ORDER_ITEMS`, la pareja (`ORDER_ID`, `PRODUCT_ID`) también identifica cada fila. `QUANTITY`, `UNIT_PRICE` y `DISCOUNT_PCT` dependen de los dos valores a la vez, no de uno solo.

## 3NF: sin dependencias transitivas

Ningún campo depende de otro que no sea clave. Por ejemplo, `PRODUCTS` guarda `CATEGORY_ID`, pero el nombre y la descripción de la categoría están solo en `CATEGORIES`.

## Decisiones de diseño

- **Relación entre pedidos y productos:** es N:M, porque un pedido tiene varios productos y un producto aparece en varios pedidos. Por eso existe la tabla intermedia `ORDER_ITEMS`.
- **`UNIT_PRICE` en `ORDER_ITEMS`:** guarda el precio en el momento de la compra. `PRODUCTS.PRICE` es el precio actual y puede cambiar, así que son datos distintos.
- **`COUNTRY` en `CUSTOMERS`:** solo se necesita el nombre del país. Una tabla `COUNTRIES` tendría sentido si hubiera más datos de cada país, como la moneda o el IVA.
- **Nombre del cliente en `ORDERS`:** no se guarda porque incumpliría la 3NF. El nombre depende de `CUSTOMER_ID`, no del pedido, y habría que actualizarlo en varios sitios.
- **Dirección de envío en `ORDERS`:** pertenece al pedido, porque puede ser distinta de la ciudad y el país del cliente.
- **`AMOUNT` en `PAYMENTS`:** es el importe del pago. Se guarda como registro propio, aunque coincida con la suma de las líneas.
- **`REVIEWS` apunta a `ORDER_ITEMS`:** así solo se puede valorar un producto comprado, y una vez por línea.
