# FWD: matriz de habilidades tipo Fallout — concepto

Idea de Jorge, 21 dic 2026. En junta se mencionó Pokémon/Pokédex; el encuadre útil es Fallout: no coleccionar empleados, sino ver atributos, habilidades por operación y asignar a cada quien donde más rinde la línea.

## Principio

La habilidad no es un número de velocidad. Es, por empleado y operación:

**certificación (puede hacerlo) × desempeño demostrado (qué tan bien) × confianza (con cuánta evidencia y qué tan reciente)**

La certificación y la seguridad son compuertas: nadie sube de nivel por rápido si no está certificado o si su calidad cae.

## Ficha del empleado (la vista Fallout)

Atributos derivados de datos de FWD, no de apreciación:

- **Velocidad**: tiempo real contra tiempo estándar de esa operación y producto.
- **Calidad**: piezas buenas a la primera (FPY), scrap y retrabajo atribuibles.
- **Consistencia**: variación entre turnos; un promedio bueno con días malos no es lo mismo que estable.
- **Polivalencia**: cuántas operaciones domina a nivel autónomo o más.
- **Recencia**: cuándo fue la última vez que corrió cada operación; la habilidad se oxida.
- **Mentoría**: nivel entrenador, solo si alguien lo certificó como tal, no se infiere de velocidad.

Perks (etiquetas que salen solas de los datos): «cuello de botella seguro», «único experto en X» (riesgo de cobertura), «listo para entrenar en Y», «habilidad oxidada en Z».

## Niveles por operación

0. Sin exposición
1. En entrenamiento (con supervisión)
2. Competente con supervisión
3. Autónomo
4. Experto / puede entrenar

El nivel lo fija certificación + evidencia; el puntaje 0–100 dentro del nivel ordena a los de igual nivel.

## Puntaje sin trampas

- Normalizar por producto/receta: comparar contra el estándar de esa corrida, no contra quien agarró el producto fácil.
- Tope a la velocidad: correr 30% arriba del estándar no suma más que 15%; si suma, incentiva saltarse pasos.
- Calidad pesa más que velocidad y puede vetar: FPY bajo congela el nivel aunque sea el más rápido.
- Muestra chica, puntaje tímido: con pocas corridas el puntaje se acerca al promedio del grupo (shrinkage) y se muestra la confianza («82, confianza baja, 3 corridas»).
- Decaimiento por recencia: meses sin correr una operación bajan confianza, no borran el historial.
- Paros no atribuibles (falta de material, falla de máquina) fuera del cálculo; si FWD no distingue causa de paro, ese es el primer dato a pedir.

## La vista que importa: asignación de línea

No «poner al mejor en todo», eso deja huecos. El tablero de línea simula movimientos y estima piezas buenas por hora de la línea completa:

- Prioriza el cuello de botella: ahí va el experto; en operaciones con holgura puede ir quien está entrenando.
- Muestra riesgo de cobertura: operaciones con un solo nivel 3+ en el turno.
- Sugiere rotación para entrenar sin perder producción: «si mueves a A a la operación 4, la línea baja 2% hoy, pero en 3 semanas tienes segundo experto».
- Respeta restricciones (ergonomía, certificaciones vencidas) sin exponer el motivo en pantalla.
- Escenario «faltó alguien»: reasignación sugerida en un clic.

## Vistas

1. **Ficha** por empleado (atributos, mejores operaciones, perks, última corrida).
2. **Matriz** empleado × operación con color por nivel y confianza.
3. **Tablero de línea** con simulación de movimientos.
4. **Cobertura**: dónde la línea depende de una sola persona.
5. **Ruta de entrenamiento**: siguiente habilidad recomendada por persona y quién puede entrenarla.

## MVP según lo que FWD ya registre

- Si FWD sabe operador por operación y piezas buenas/scrap: MVP directo con ficha + matriz en una línea piloto.
- Si solo sabe estación, no operador: fase cero es escaneo de gafete al entrar a la estación; sin eso, todo puntaje es ficción.
- Si no hay tiempos estándar por producto: arrancar solo con niveles de certificación + FPY, y velocidad relativa contra la mediana de la operación.

## Cuidados

- Uso inicial: asignación y entrenamiento, no disciplina ni ranking público. Si la gente siente que es castigo, empieza a jugarle al sistema (elegir producto fácil, esconder scrap).
- Nada de tabla de «peores». La ficha es del empleado y su líder; la matriz, de planeación.
- Validar contra la realidad: que los líderes revisen si el nivel calculado cuadra con lo que ven en piso antes de usarlo para mover gente.

## Preguntas que definen el diseño

1. ¿FWD registra operador por operación (login/gafete) o solo estación?
2. ¿Registra piezas buenas, scrap y retrabajo por operación y operador?
3. ¿Hay tiempos estándar por producto, y causas de paro?
4. ¿Ya existen niveles de certificación definidos, o se crean?
