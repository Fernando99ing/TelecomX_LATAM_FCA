# 📊 Análisis de Retención de Cliente - Telecom X

![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-%23ffffff.svg?style=for-the-badge&logo=Matplotlib&logoColor=black)
![Seaborn](https://img.shields.io/badge/Seaborn-blue?style=for-the-badge)

Este proyecto realiza un análisis profundo sobre la evasión de clientes para una empresa de telecomunicaciones. A través de la limpieza de datos, ingeniería de variables y análisis exploratorio (EDA), identificamos los factores clave que influyen en la decisión de un cliente de abandonar el servicio.

## 🎯 Objetivo del Proyecto
El objetivo principal es identificar patrones críticos en el comportamiento de los clientes para proponer estrategias de retención proactivas, reduciendo así la tasa de pérdida y optimizando la rentabilidad.

---

## 🛠️ Proceso de Datos
El dataset original contenía información anidada en formato JSON, la cual fue procesada siguiendo estos pasos:

1.  **Aplanado de Datos (Flattening):** Conversión de estructuras JSON anidadas (`customer`, `phone`, `internet`, `account`) a un formato tabular plano.
2.  **Limpieza:** Tratamiento de valores nulos en la columna de cargos totales y corrección de tipos de datos (de texto a numérico).
3.  **Ingeniería de Variables:** Creación de la métrica `Cuentas_Diarias` (Cargo Mensual / 30) para normalizar el análisis de costos.
4.  **Estandarización:** Traducción de variables al español y binarización de categorías para facilitar el análisis estadístico.

---

## 📈 Hallazgos Principales (Insights)

A través de las visualizaciones generadas, se identificaron los siguientes puntos críticos:

* **Tasa de Abandono:** Aproximadamente el **26.5%** de los clientes han dejado la compañía.
* **Zona de Riesgo Temporal:** La mayor parte de la evasión ocurre en los primeros **6 meses** de antigüedad.
* **Tipo de Contrato:** Los contratos **Mes a Mes** presentan una tasa de fuga drásticamente superior a los contratos anuales o bienales.
* **Barrera de Costo:** Los clientes que abandonan suelen tener cargos mensuales promedio más altos, lo que sugiere una alta sensibilidad al precio.
* **Servicios "Sticky":** Los clientes con más servicios adicionales (Seguridad Online, Soporte Técnico) muestran una lealtad significativamente mayor.



---

## 💡 Recomendaciones Estratégicas
Basado en los datos, se proponen las siguientes acciones:

* **Fidelización Temprana:** Implementar descuentos u ofertas especiales durante el primer semestre de contrato para superar la "barrera crítica" de los 6 meses.
* **Incentivos de Migración:** Promover el cambio de contratos mensuales a anuales mediante bonificaciones o servicios premium gratuitos.
* **Automatización de Pagos:** Fomentar métodos de pago automáticos (Tarjeta/Transferencia) sobre el cheque electrónico para reducir la fricción en la renovación.
* **Cross-selling de Seguridad:** Ofrecer paquetes de soporte técnico y seguridad a clientes de alto valor que aún no los poseen.

---

## 🗂️ Estructura del Repositorio
* `Proyecto__Telecom.ipynb`: Notebook principal con todo el código y análisis.
* `README.md`: Resumen ejecutivo del proyecto (este archivo).

---

## ✒️ Autor
* **Fernando Contreras Albarrán,** - [GitHub](https://github.com/Fernando99ing)
* Proyecto desarrollado como parte del desafío de análisis de datos con Python y Pandas.
