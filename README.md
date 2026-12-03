# 📊 Análisis Exploratorio de Datos: Videojuegos (VGChartz 2024)

Análisis exploratorio (EDA) de un dataset de **64.016 videojuegos** de VGChartz, hecho con **Python, Pandas y Matplotlib**. El objetivo es entender qué géneros y consolas dominan el catálogo, cómo cambia la oferta entre PS4 y PC, cómo evolucionaron los lanzamientos en el tiempo y qué tan completos están los datos.

---

## 🔎 Hallazgos principales

**1. La PC es la plataforma con más títulos del dataset, por mucha diferencia.**
Tiene 12.617 juegos, casi 4 veces más que la segunda (PS2, 3.565) y la tercera (DS, 3.288). PS4 aparece en el 4.º lugar con 2.878.

![Top 10 consolas](docs/consolas_top10.png)

**2. "Misc" y "Action" son los géneros con más títulos.**
Misc (9.304) y Action (8.557) lideran, seguidos por Adventure (6.260) y Role-Playing (5.721). Que "Misc" sea el primero indica que una parte grande del catálogo está clasificada de forma genérica.

![Top 10 géneros](docs/generos_top10.png)

**3. PS4 y PC tienen catálogos distintos.**
En PS4, Action representa el 18,45% de sus juegos y Action-Adventure el 9,35%. En PC pesan más Adventure (14,58%) y Strategy (12,91%, contra solo 3,13% en PS4).

![PS4 vs PC](docs/ps4_vs_pc.png)

**4. Los lanzamientos tuvieron un pico en 2009 (4.360 juegos) y otro menor en 2014 (2.896).**
Desde 2021 la cantidad cae fuerte. Esa caída probablemente se deba, en parte, a que los datos más recientes están incompletos, algo que no pude confirmar con este dataset.

![Lanzamientos por año](docs/lanzamientos_por_anio.png)

**5. Quiénes publican más desde 2010.**
Ubisoft (710), Sega (538) y Electronic Arts (527) encabezan la lista. Desde 2014, el podio es Ubisoft (331), Square Enix (322) y Namco Bandai Games (303). Action representa el 16,0% de los juegos publicados desde 2014.

**6. En Sports, la PC también lidera en cantidad de títulos** (576), seguida de PS2 (561) y PS (396). Como la PC tiene más juegos en general, esto refleja en parte el tamaño de su catálogo y no solo la popularidad del género.

---

## ⚠️ Calidad de los datos

- **13,81% de los juegos (8.842) tiene "Unknown" como publisher.**
- **11% no tiene fecha de lanzamiento**, por lo que quedan fuera del análisis temporal.
- **La mayoría de las columnas de ventas tienen muchos faltantes:** `total_sales` está vacía en ~70% de los registros y `critic_score` en ~90%. Por eso este análisis se centra en cantidad de títulos y no en ventas.
- Cada fila es un **juego en una consola**. Si un título salió en varias plataformas, aparece varias veces. Las comparaciones cuentan títulos por plataforma, no juegos únicos.

---

## 🛠️ Tecnologías

- Python
- Pandas (limpieza y agrupación)
- Matplotlib (visualización)
- Jupyter Notebook

---

## 📂 Estructura del proyecto

```
video-game-data-analysis/
├── Data_sets/Videojuegos/
│   ├── vgchartz-2024.csv
│   └── vg_data_dictionary.csv
├── docs/                      # gráficos usados en este README
├── exploracion_final.ipynb    # análisis completo
├── requirements.txt
└── README.md
```

**Fuente de los datos:** VGChartz 2024 Video Game Dataset (diccionario de columnas en `vg_data_dictionary.csv`).

---

## ▶️ Cómo ejecutarlo

```bash
git clone https://github.com/Des1857/video-game-data-analysis.git
cd video-game-data-analysis
pip install -r requirements.txt
jupyter notebook exploracion_final.ipynb
```

---

## 📜 Licencia

Este proyecto se distribuye bajo la licencia MIT.
