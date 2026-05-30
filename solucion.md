# Solución: Análisis del Titanic

## Pregunta 1 / Question 1
**¿Qué género y categoría de boleto tenía más probabilidades de salvarse del hundimiento del Titanic?**
**Which genre and ticket category was most likely to be saved from the sinking of the Titanic?**

### Respuesta / Answer
**Mujeres (female) de 1.ª clase (Pclass=1)** — 96.8% de supervivencia.

| Sexo   | Clase | Supervivencia |
|--------|-------|--------------:|
| female | 1     | 96.8%         |
| female | 2     | 92.1%         |
| female | 3     | 50.0%         |
| male   | 1     | 36.9%         |
| male   | 2     | 15.7%         |
| male   | 3     | 13.5%         |

### Análisis
Se agruparon los pasajeros por `Sex` y `Pclass` y se calculó la media de `Survived`. El grupo con el valor más alto fue `female` + `Pclass=1`.

---

## Pregunta 2 / Question 2
**¿Quién fue la persona que más gastó en su boleto y no sobrevivió?**
**Who is the person who spent the most on their ticket and didn't survive?**

### Respuesta / Answer
**Mr. Charles Alexander Fortune** — Pagó **$263.00** por su pasaje (1.ª clase, embarcó en Southampton) y no sobrevivió.

| Campo    | Valor                          |
|----------|--------------------------------|
| Name     | Fortune, Mr. Charles Alexander |
| Sex      | male                           |
| Pclass   | 1                              |
| Fare     | 263.0                          |
| Embarked | S (Southampton)                |

### Análisis
Se filtraron los pasajeros que no sobrevivieron (`Survived == 0`) y se seleccionó el registro con el `Fare` más alto.

---

## Implementación en el Dashboard
Las respuestas se muestran en el dashboard de Streamlit mediante:
- Una tarjeta o columna destacada con la tasa de supervivencia más alta (`female` + `Pclass=1`).
- Una tarjeta o columna destacada con el nombre del pasajero que más pagó y no sobrevivió.
