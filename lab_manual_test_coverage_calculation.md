# Práctica de Laboratorio: Cálculo Manual de Cobertura de Pruebas (Test Coverage)

**Asignatura:** Modelos de Evaluación de Software
**Tema:** Métricas de Código y Cobertura de Pruebas

---

## 1. Objetivo de la Práctica
El objetivo de este ejercicio es comprender cómo se calculan manualmente las métricas de cobertura de pruebas (Test Coverage). Al finalizar, deberás ser capaz de identificar caminos de ejecución, sentencias no probadas y calcular los porcentajes exactos de cobertura de líneas y de ramas (branches) para un bloque de código específico.

## 2. Código a Evaluar

A continuación se presenta la función `checkDiscount`, la cual calcula el porcentaje de descuento que se le otorgará a un cliente basado en su edad y el tiempo que lleva con su membresía. 

*(Nota: Se ha corregido un pequeño error de sintaxis en la asignación final respecto al requerimiento original para que el código sea ejecutable).*

```javascript
function checkDiscount(age, membershipDuration) {
  let discount;                                     
  if (age > 60) {                                   
    discount = 30; // Senior discount               
  } else if (membershipDuration > 5) {
    discount = 15; // Loyalty discount
  } else {
    discount = 0;  // No discount
  }
  return discount;
}
```

## 3. Script de Pruebas Actual (Test Suite)
El equipo de QA ha escrito el siguiente script de pruebas utilizando un enfoque básico. Analiza detenidamente qué valores se están enviando a la función y qué flujo de control activa cada prueba.

```javascript
// Prueba 1: Cliente de la tercera edad, membresía reciente
const test1 = checkDiscount(65, 2);
console.assert(test1 === 25, "Test 1 Falló: Debería ser 25");
// Prueba 2: Cliente joven, membresía reciente
const test2 = checkDiscount(30, 2);
console.assert(test2 === 0, "Test 2 Falló: Debería ser 0");
console.log("Ejecución de pruebas finalizada.");
```

## 4. Instrucciones para el Alumno
Mapeo de Caminos: Dibuja mentalmente (o en papel) el grafo de control de flujo de la función.
  1. Traza de Ejecución: Sigue paso a paso la Prueba 1 y la Prueba 2 marcando qué líneas de código se ejecutan y qué decisiones (verdadero/falso) se toman.
  2. Cálculo de Métricas: Completa las tablas de la Sección 5 con las medidas y métricas solicitadas.
  3.  Análisis: Identifica qué caso de uso (ruta) está faltando en el script de pruebas actual.


## 4. Instrucciones para el Alumno

1. **Mapeo de Caminos:** Dibuja mentalmente (o en papel) el grafo de control de flujo de la función.
2. **Traza de Ejecución:** Sigue paso a paso la **Prueba 1** y la **Prueba 2** marcando qué líneas de código se ejecutan y qué decisiones (verdadero/falso) se toman.
3. **Cálculo de Métricas:** Completa las tablas de la Sección 5 con las medidas y métricas solicitadas, considerando los lineamientos de calidad de producto (alineados a ISO/IEC 25000) para la mantenibilidad y fiabilidad del software.
4. **Análisis:** Identifica qué caso de uso (ruta) está faltando en el script de pruebas actual.

---

## 5. Tablas de Registro de Métricas (Para completar)

Rellena las siguientes tablas basándote **únicamente** en la ejecución del Script de Pruebas provisto.

### Tabla A: Análisis de Ramas (Branch Coverage)

Identifica cada punto de decisión (`if` / `else if`) y marca si el script de pruebas actual evalúa el escenario `Verdadero` y el escenario `Falso`.

| Punto de Decisión (Condición) | ¿Se evaluó como TRUE? (Sí/No) | ¿Se evaluó como FALSE? (Sí/No) |
| :--- | :---: | :---: |
| `if (age > 60)` | [ ] | [ ] |
| `else if (membershipDuration > 5)` | [ ] | [ ] |

### Tabla B: Análisis de Caminos (Path Coverage)

Identifica las rutas posibles que puede tomar el código y marca cuáles han sido cubiertas por el script.

| Ruta / Camino Lógico | Descripción del Caso | ¿Cubierto por el Test? (Sí/No) |
| :--- | :--- | :---: |
| **Camino 1** | Edad > 60 | [ ] |
| **Camino 2** | Edad <= 60 Y Membresía > 5 | [ ] |
| **Camino 3** | Edad <= 60 Y Membresía <= 5 | [ ] |

### Tabla C: Resumen de Métricas (Test Coverage Metrics)

Calcula los porcentajes finales utilizando las fórmulas estándar de métricas de calidad.

| Métrica | Fórmula / Cálculo Manual | Resultado Final (%) |
| :--- | :--- | :---: |
| **Branch Coverage** | `(Ramas ejecutadas / Total de ramas posibles) * 100` | `%` |
| **Path Coverage** | `(Caminos cubiertos / Total de caminos lógicos) * 100` | `%` |

---

## 6. Preguntas de Reflexión

1. ¿Qué líneas específicas del código fuente de `checkDiscount` **nunca** se ejecutaron durante estas pruebas?
2. Escribe una **Prueba 3** en JavaScript que logre llevar la cobertura de caminos (Path Coverage) al 100%:

```javascript
// Escribe tu Prueba 3 aquí:
const test3 = checkDiscount( __ , __ );
console.assert(test3 === __, "Test 3 Falló");
