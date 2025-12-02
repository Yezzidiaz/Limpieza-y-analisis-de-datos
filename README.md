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
- ¿Qué categorías consumen los diferentes segmentos?
- ¿Cómo automatizar filtros por categoría?

## 🎯 Objetivos principales

- Limpieza básica y avanzada en estructuras tipo lista.
- Estandarizar nombres, edades y categorías.
- Construir `users_clean` para análisis confiables.
- Calcular ingresos totales.
- Identificar segmentos clave:
  - 🧒 Jóvenes (<30 años)
  - 💰 Jóvenes con alto gasto (>1000)
  - 👕 Compradores de categorías específicas

## 🧹 Limpieza de datos

### 1️⃣ Limpieza inicial de un registro

- Eliminación de espacios y guiones bajos.
- División del nombre en `[nombre, apellido]`.
- Conversión de edad a entero.

Ejemplo procesado:

```python
['32415', ['mike', 'reed'], 32, ['ELECTRONICS', 'SPORT', 'BOOKS'], [894, 213, 173]]
2️⃣ Normalización de categorías
Las categorías se pasaron de:

css
Copy code
['ELECTRONICS', 'SPORT', 'BOOKS']
a

css
Copy code
['electronics', 'sport', 'books']
3️⃣ Función reutilizable: clean_user()
python
Copy code
def clean_user(user):
    name = user[1].strip().replace("_", " ").split()
    age = int(user[2])
    categories = [cat.lower() for cat in user[3]]
    return [user[0], name, age, categories, user[4]]
4️⃣ Limpieza completa de users_raw
De esta forma se obtuvo users_clean:

python
Copy code
[
  ['32415', ['mike', 'reed'], 32, ['electronics', 'sport', 'books'], [894, 213, 173]],
  ['31980', ['kate', 'morgan'], 24, ['clothes', 'books'], [439, 390]],
  ['32156', ['john', 'doe'], 37, ['electronics', 'home', 'food'], [459, 120, 99]],
  ...
]
📊 Análisis del negocio
💵 Paso 5: Ingresos totales
python
Copy code
revenue = 0
for user in users_clean:
    revenue += sum(user[4])
print(revenue)  # 9189
🔹 Ingreso total generado: 9189

🧒 Paso 6: Usuarios menores de 30 años
python
Copy code
for user in users_clean:
    if user[2] < 30:
        print(user[1][0])
Resultado:

nginx
Copy code
kate
samantha
emily
jose
james
💰 Paso 7: Jóvenes con alto gasto (>1000)
python
Copy code
for user in users_clean:
    if user[2] < 30 and sum(user[4]) > 1000:
        print(user[1][0])
Resultado:

nginx
Copy code
samantha
james
👕 Paso 8: Usuarios que compran ropa ("clothes")
python
Copy code
for user in users_clean:
    if "clothes" in user[3]:
        print(user[1][0], user[2])
Resultado:

nginx
Copy code
kate 24
samantha 29
maria 33
lisa 35
james 28
🔁 Paso 9: Función para filtrar clientes por categoría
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
Ejemplo con 'home':

python
Copy code
[
  ['32156', 'john doe', 37, 678],
  ['32984', 'david white', 41, 806],
  ['33001', 'emily brown', 26, 951],
  ['33912', 'jose martinez', 22, 917],
  ['34009', 'lisa wilson', 35, 847]
]
✅ Conclusiones
- Se estandarizaron nombres, edades y categorías.
- Se creó una base limpia, uniforme y apta para análisis.
- El ingreso total fue 9189, basado en 10 clientes.
- Se identificaron:
- Usuarios jóvenes
- Jóvenes con alto gasto
- Compradores de categorías específicas

El proyecto demuestra cómo convertir datos crudos en listas anidadas en información valiosa para marketing, segmentación y análisis financiero.
