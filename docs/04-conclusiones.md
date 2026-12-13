# 04. Conclusiones

Las cifras del motor vienen de [02-motor.md](./02-motor.md) y las del servicio de
[03-despliegue.md](./03-despliegue.md) y `mediciones/servicio.csv`.

## Sobre el motor

**El gaussiano escala mal por memoria, no por cómputo.** La versión paralela pasa
de 967 ms con un hilo a 321 ms con ocho, una eficiencia del 38 %. El perfilado
mostró que el intermedio `T` ocupa 384 MiB y que buena parte del tiempo de sistema
se va en tocar esas páginas. La versión por bloques no cambia la aritmética, solo
el recorrido de la memoria, y es 1.7 veces más rápida con cualquier número de
hilos, incluido uno. La lección es que antes de agregar hilos conviene mirar
cuántos bytes mueve cada uno.

**Acumular en privado es la diferencia entre escalar y empeorar.** El histograma
con acumulador compartido tarda 92 ms con un hilo y alrededor de 180 ms con dos o
más: los hilos pasan el tiempo peleando por las mismas líneas de caché. Con
histogramas privados por hilo y una suma al final baja a unos 4 ms.

**La parte secuencial de Otsu es pequeña.** El barrido de los 256 umbrales es una
fracción mínima del tiempo, así que Amdahl no lo pone como límite; lo que limita
el escalado en esta máquina son los costos de crear y sincronizar hilos y el
ancho de banda de memoria.

**La corrección se comprobó byte a byte.** La salida paralela es idéntica a la
secuencial con 1 y 8 hilos para todos los filtros, y la integración continua lo
vuelve a comprobar en cada push.

## Sobre el servicio

**Dos niveles de paralelismo, dos cuellos de botella distintos.** OpenMP reduce el
tiempo de una imagen hasta que se agota el ancho de banda de memoria. Repartir el
lote entre trabajadores aumenta el número de imágenes por segundo, pero solo si
los trabajadores tienen CPU propia.

**En una sola máquina, más trabajadores no son más núcleos.** En el portátil de 8
hilos lógicos, pasar de 1 a 4 trabajadores llevó el throughput de 8.29 a 10.13
imágenes por segundo: una aceleración de 1.22, lejos de 4. Un solo trabajador ya
usa los 8 hilos con OpenMP; con cuatro, el tiempo del motor por imagen sube de
unos 120 ms a entre 314 y 393 ms, porque los cuatro motores se reparten los mismos
núcleos y la misma memoria. El 22 % que se gana viene de solapar lo que un motor
no paraleliza (leer y escribir el archivo temporal, el barrido de Otsu, la
respuesta HTTP y el código de Python) con el cómputo de los otros.

**En el clúster, cada réplica trae sus núcleos.** En EKS, con una réplica por
nodo y 2 CPU reservadas para cada una, pasar de 1 a 3 réplicas subió el
throughput de 5.44 a 11.06 imágenes por segundo: una aceleración de 2.03 y una
eficiencia del 68 %. Escalar horizontalmente funcionó, pero no llegó a 3. El
reparto de kube-proxy es aleatorio, así que con 16 imágenes una réplica termina
con más trabajo que las otras y el lote espera a esa. Además el lote dura poco
más de un segundo con 3 réplicas, y en ese tiempo pesan el arranque del
despachador, la última imagen que se procesa sola y la copia de 16 MiB por
imagen entre pods. Un lote más largo o un reparto por cola (cada trabajador pide
la siguiente imagen cuando termina) acercaría la aceleración a 3.

**Comparación entre entornos.** Una réplica en EKS, con 2 vCPU de un m5.xlarge,
procesó el lote en 2.94 s; un trabajador local con 8 hilos lógicos, en 1.93 s. Por
núcleo la nube no es más rápida. Pero con 3 réplicas, 6 vCPU en tres nodos, bajó a
1.45 s, menos que los 1.58 s del portátil con 4 trabajadores sobre sus 8 hilos.
La diferencia está en cómo crece cada uno: en la nube, cada réplica trae CPU y
memoria propias y el throughput sube con las réplicas (×2.03 con 3); en una
máquina el techo es el número de núcleos, y agregar trabajadores apenas lo mueve
(×1.22 con 4).

**Mover la imagen en crudo fue suficiente.** En la corrida local con 4
trabajadores, el trabajador `172.18.0.2` recibió 4 imágenes con tiempos de motor
(`X-Tiempo-Ms`) de 393, 364, 358 y 355 ms: 1.47 s de motor en un lote de 1.79 s,
el 82 %. Además, entre que el trabajador registra la respuesta y el despachador
anota la imagen como lista pasan entre 10 y 50 ms, que incluyen enviar los 4 MiB del resultado. La serialización, la red y
Python son una parte pequeña; el costo está en el motor, que es donde se
paralelizó.

## Sobre la automatización

- Cada push compila con `-Wall -Wextra`, corre las pruebas byte a byte y pasa por
  SonarQube. Un cambio que rompe la igualdad con la versión secuencial no llega a
  `main` sin que se note.
- Todo lo que está en el clúster sale de YAML versionado y de un flujo de Actions.
  Las imágenes llevan el SHA del commit, así que siempre se sabe qué código corre.
- La sonda `/readyz` con prueba de arranque evitó mandar tráfico a un trabajador
  cuyo motor no corría, y `kubectl rollout status` hace fallar el flujo en vez de
  dejar un despliegue a medias.
- El apagado también está en un flujo, con la evidencia en el resumen de la
  corrida. Borrar el PVC antes del clúster evita que quede un disco cobrando.

## Qué haríamos distinto

- Medir el servicio con un lote de imágenes distintas. El generador produce
  siempre la misma, lo que sirve para el throughput pero no ejercita casos como
  imágenes de tamaños mezclados, donde el reparto por turno deja de ser justo.
- Con más tiempo, reemplazar el reparto aleatorio de kube-proxy por un Service
  *headless* y reparto por turno en el despachador, como en Compose, o por una cola
  de la que los trabajadores tomen trabajo cuando estén libres.
- Medir la cadena completa con 1, 2, 4 y 8 hilos en el motor, para poder separar
  en el servicio cuánto de la ganancia viene de cada nivel de paralelismo.
