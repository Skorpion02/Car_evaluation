# Car Evaluation 🚗

![Last Commit](https://img.shields.io/github/last-commit/Skorpion02/Car_evaluation?style=flat-square)

A **Power BI** report analysing vehicle acquisition operations, built on the
[UCI Car Evaluation dataset](https://archive.ics.uci.edu/dataset/19/car+evaluation)
enriched with an operation ID and an operation date (2020–2023).

## 📂 Dataset

| File | Description |
|------|-------------|
| `car_evaluation.xlsx` | Original UCI Car Evaluation data (1,728 rows, no header): buying, maint, doors, persons, lug_boot, safety, class. |
| `Conjunto de datos (Adquisición de vehiculos).xlsx` | Dataset used by the report (1,728 rows): `Identificador`, `Fec. Operación`, `Rango de precio`, `Nivel de Mantenimiento`, `N. Puertas`, `N. Personas`, `Tamaño maletero`, `Seguridad`, `Estado del Vehiculo` (unacc / acc / good / vgood). |

## 📊 Report (`Car_evaluation.pbix`)

Data model: fact table `HEC_Ventas_Coches` and a measures table `TMedidas_Ventas`
(measure `Numero_Operaciones`, number of operations).

| Page | Content |
|------|---------|
| **12 . a.** – Sales by number of doors | Pie and donut charts of operations by `N. Puertas`; line chart of operations by year. |
| **12. b.** – Sales by boot size | Bar and column charts of operations by `Tamaño maletero`. |
| **12. c.** – Sales by price range | Bar and column charts of operations by price range (`Rng_Precios`). |

## 🛠️ How to open

1. Clone the repository:
   ```bash
   git clone https://github.com/Skorpion02/Car_evaluation.git
   ```
2. Open `Car_evaluation.pbix` in **Power BI Desktop**.
3. If prompted, point the data source to `Conjunto de datos (Adquisición de vehiculos).xlsx` and refresh.

## 🗂️ Project Structure

```
Car_evaluation/
├── Car_evaluation.pbix
├── car_evaluation.xlsx
├── Conjunto de datos (Adquisición de vehiculos).xlsx
└── README.md
```

---

> Made with ❤️ by [Skorpion02](https://github.com/Skorpion02)
