# ☕ Gestión de Cafetería – Lógica del Sistema

Aplicación de **consola en Python** que simula la lógica de un sistema de gestión de una cafetería. Permite registrar ventas, reponer el inventario y consultar el estado del negocio desde un menú interactivo.

## 📌 Descripción

Proyecto introductorio de lógica de programación. Practica el uso de funciones, el control de estado (dinero, inventario y ventas), estructuras de decisión y un menú dentro de un ciclo principal.

## 🎮 Menú principal

```
1. Registrar venta
2. Reponer inventario
3. Ver estado
4. Cerrar cafetería
```

## 📜 Funcionamiento

Al iniciar, el usuario ingresa el **nombre de la cafetería** y el **monto** de cada venta. El sistema parte con **50 unidades de inventario**, **0 de dinero** y **0 ventas**.

| Opción | Acción | Efecto |
|---|---|---|
| **1. Registrar venta** | Vende un producto | −1 inventario, +monto al dinero acumulado, +1 venta |
| **2. Reponer inventario** | Agrega unidades al stock | Suma la cantidad ingresada al inventario |
| **3. Ver estado** | Consulta el negocio | Cafetería, dinero acumulado, inventario y ventas |
| **4. Cerrar cafetería** | Finaliza el programa | Cierra el ciclo principal |

## 🧩 Diseño

- **Estado**: `nombre_cafeteria`, `monto`, `dinero`, `inventario` y `ventas_realizadas`.
- **Funciones por responsabilidad**: `mostrar_menu`, `registrar_venta`, `reponer_inventario`, `consultar_estado` y `cerrar_cafeteria`.
- **Ciclo principal** (`main`) que muestra el menú y procesa la opción con `match/case` hasta que el usuario decide cerrar.

## 📁 Estructura del repositorio

| Archivo | Descripción |
|---|---|
| `GestionCafeteria.py` | Código fuente de la aplicación. |

## 🛠️ Tecnologías

- Python 3.10 o superior (usa `match/case`)

## 🚀 Cómo ejecutarlo

1. Clona el repositorio:
```bash
   git clone https://github.com/Astra-Dev01/Gestion_Cafeteria.git
   cd Gestion_Cafeteria
```
2. Ejecuta el programa:
```bash
   python GestionCafeteria.py
```

## 🔮 Posibles mejoras

- Manejar el caso de inventario agotado (hoy la venta y la reposición no devuelven un valor válido cuando el stock llega a 0).
- Validar las entradas numéricas para evitar que el programa se detenga con texto.
- Manejar varios productos con precios y stock propios, en lugar de un monto único.
- Persistir los datos (archivo o base de datos) y generar un reporte de ventas.
- Separar la lógica en clases (`Cafeteria`, `Producto`, `Venta`).

## 👤 Autor

Desarrollado por [Astra-Dev01](https://github.com/Astra-Dev01).
