# 🧹 Limpieza y análisis de datos — Store 1

<p align="center">
  <img src="https://img.shields.io/badge/Python-Lists%20%26%20Loops-blue?logo=python" />
  <img src="https://img.shields.io/badge/Data%20Cleaning-Estructuras%20Anidadas-orange" />
  <img src="https://img.shields.io/badge/Proyecto-Limpieza%20%26%20Análisis-success" />
  <img src="https://img.shields.io/badge/Store-1-%230084ff" />
  <img src="https://img.shields.io/badge/Status-Completado-brightgreen" />
</p>

---

## 📌 Descripción del proyecto

Este proyecto corresponde a la **segunda fase** del análisis de clientes de **Store 1**.  
El objetivo principal es **limpiar, transformar y analizar** una base de datos cruda almacenada en **listas anidadas**, para responder preguntas clave del negocio, como:

- ¿Quiénes son los clientes jóvenes y de alto valor?
- ¿Cuánto ha facturado la tienda en total?
- ¿Qué categorías de productos consumen distintos segmentos de clientes?
- ¿Cómo automatizar filtros por categoría para marketing segmentado?

Los registros tienen la siguiente estructura:

```python
[user_id, user_name, user_age, fav_categories, total_spendings]
Por ejemplo:

python
Copy code
['32415', ' mike_reed ', 32.0, ['ELECTRONICS', 'SPORT', 'BOOKS'], [894, 213, 173]]
🎯 Objetivos principales
Realizar limpieza básica y avanzada sobre datos en listas.

Estandarizar nombres, edades y categorías.

Construir una versión limpia y reutilizable de la base: users_clean.

Calcular ingresos totales de la tienda.

Identificar:

🧒 Usuarios menores de 30 años

💰 Jóvenes con alto gasto

👕 Clientes que compran cierta categoría (por ejemplo, clothes o home)

🧹 Proceso de limpieza de datos
1️⃣ Limpieza inicial de un registro
Sobre un usuario de ejemplo se realizaron:

strip() y replace("_", " ") para:

Eliminar espacios extra.

Reemplazar guiones bajos por espacios.

split() para separar el nombre completo en [nombre, apellido].

Conversión de la edad de float → int.

python
Copy code
['32415', ['mike', 'reed'], 32, ['ELECTRONICS', 'SPORT', 'BOOKS'], [894, 213, 173]]
2️⃣ Normalización de categorías
Conversión de las categorías a minúsculas para evitar inconsistencias:

python
Copy code
['ELECTRONICS', 'SPORT', 'BOOKS'] → ['electronics', 'sport', 'books']
Se usó un bucle y el método .lower() para construir una nueva lista normalizada.

3️⃣ Función reutilizable clean_user()
Se encapsuló la lógica de limpieza en una función:

Limpieza y división del nombre (strip(), replace(), split()).

Conversión de edad a entero.

Conversión de categorías a minúsculas.

Conservación de la lista de gastos.

python
Copy code
def clean_user(user):
    name = user[1].strip().replace("_", " ").split()
    age = int(user[2])
    categories = [cat.lower() for cat in user[3]]
    return [user[0], name, age, categories, user[4]]
4️⃣ Construcción de la base limpia users_clean
Se aplicó clean_user() a cada registro de users_raw para obtener:

python
Copy code
[
  ['32415', ['mike', 'reed'], 32, ['electronics', 'sport', 'books'], [894, 213, 173]],
  ['31980', ['kate', 'morgan'], 24, ['clothes', 'books'], [439, 390]],
  ...
]
Esto permite trabajar de forma mucho más ordenada con nombres, edades, categorías y montos.

📊 Análisis y métricas de negocio
💵 Paso 5: Ingresos totales
Se recorrió users_clean sumando los gastos de cada usuario con sum().

Se acumuló el resultado en la variable revenue.

python
Copy code
revenue = 9189
👉 Este valor representa el ingreso total generado por los 10 clientes analizados.

🧒 Paso 6: Usuarios menores de 30 años
Se filtraron usuarios con edad < 30 e imprimieron solo sus nombres:

text
Copy code
kate
samantha
emily
jose
james
Estos clientes son candidatos ideales para campañas orientadas a jóvenes.

💰 Paso 7: Jóvenes con alto gasto
Criterios:

Edad < 30

Suma de gastos > 1000

Resultado:

text
Copy code
samantha
james
Estos perfiles combinan juventud + alto gasto, ideales para programas de fidelización premium.

👕 Paso 8: Usuarios que compraron "clothes"
Se identificaron los clientes que tienen "clothes" entre sus categorías:

text
Copy code
kate 24
samantha 29
maria 33
lisa 35
james 28
Esto ayuda a diseñar promociones específicas para moda/ropa.

🔁 Paso 9: Función para filtrar por categoría
Se creó la función genérica:

python
Copy code
def get_clients_by_category(users, category):
    result = []
    for user in users:
        if category in user[3]:
            user_id = user[0]
            full_name = user[1][0] + " " + user[1][1]
            age = user[2]
            total_spent = sum(user[4])
            result.append([user_id, full_name, age, total_spent])
    return result
Ejemplo con la categoría 'home':

python
Copy code
[
  ['32156', 'john doe', 37, 678],
  ['32984', 'david white', 41, 806],
  ['33001', 'emily brown', 26, 951],
  ['33912', 'jose martinez', 22, 917],
  ['34009', 'lisa wilson', 35, 847]
]
Esta función permite automatizar análisis por categoría y detectar segmentos de alto valor por tipo de producto.

✅ Conclusiones generales
Se realizó una limpieza completa de los datos:

Nombres estandarizados en listas [nombre, apellido].

Edades convertidas a enteros.

Categorías en minúsculas para evitar inconsistencias.

Se construyó una base limpia (users_clean) que sirve como punto de partida para análisis más avanzados.

Se calcularon:

Ingresos totales de la muestra: 9189.

Segmentos jóvenes y jóvenes de alto gasto.

Clientes por categoría (clothes, home, etc.) mediante funciones reutilizables.

Se respondieron preguntas clave del negocio:

¿Quiénes son los clientes jóvenes?

¿Quiénes gastan más de 1000 siendo menores de 30?

¿Qué usuarios compran ciertas categorías?

En conjunto, este proyecto muestra cómo usar Python y estructuras básicas (listas, bucles, condicionales) para pasar de datos crudos a información accionable para el negocio.
