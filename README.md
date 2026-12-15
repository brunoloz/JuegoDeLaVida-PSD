# Juego de la Vida de Conway — Paralelización con MPI

Implementación distribuida del **Juego de la Vida de Conway** desarrollada en C con **MPI** (Message Passing Interface) y **SDL2**.

Simula la evolución de cada célula sobre un tablero **toroidal** repartiendo el cómputo entre múltiples procesos para reducir el tiempo de ejecución, incorporando visualización gráfica en tiempo real y eventos periódicos de cataclismo.

<p align="center">
  <img align="middle" width="297" height="302" alt="image" src="https://github.com/user-attachments/assets/71d4b8f9-a888-471d-94d1-76ff1032747a" />
  &emsp;&emsp;
  <img align="middle" width="600" height="206" alt="image" src="https://github.com/user-attachments/assets/00ae281c-567b-4fb7-87c6-2a18ebb9cee6" />
</p>


## Estrategia de paralelización
* **Arquitectura Master-Worker:** El proceso `MASTER` (`rank 0`) inicializa el tablero, reparte franjas de filas, gestiona los cataclismos y pinta el resultado con SDL2. Los `size - 1` procesos `WORKER` calculan el siguiente estado de sus celdas asignadas.
* **Descomposición 1D por filas y *Zero-Copy*:** El tablero se almacena en un array 1D. El maestro envía únicamente la submatriz asignada junto con sus filas fantasma superior e inferior (`top` y `bottom`) usando aritmética de punteros, resolviendo los bordes toroidales verticales sin duplicar el tablero.
* **Modos de distribución:**
  * **Estático:** Reparto equitativo de filas calculado una sola vez antes de iniciar las iteraciones.
  * **Dinámico:** Reparto bajo demanda por bloques de tamaño `grainSize`, adaptándose a nodos heterogéneos y al coste variable de `calculateLonelyCell()`.

## Conceptos de Programación de Sistemas Distribuidos involucrados
* **Comunicación punto a punto:** Uso de `MPI_Send` y `MPI_Recv` con etiquetas (`tag`) para estructurar el protocolo de intercambio de datos y señales de control (`END_PROCESSING`).
* **Recepción dinámica:** Uso de `MPI_ANY_SOURCE` y `MPI_Status` (`status.MPI_SOURCE`) en el maestro para recoger resultados conforme terminan los trabajadores sin mezclar mensajes.
* **Balanceo de carga y granularidad:** Compromiso entre equilibrar cómputo irregular (multiplicación de matrices en celdas aisladas) y minimizar la latencia de red al ajustar `grainSize`.
* **Memoria distribuida:** Gestión independiente de buffers locales en cada proceso y sincronización implícita al cierre de cada iteración.


## Compilación y ejecución

La ejecución requiere al menos 3 procesos (1 master + 2 workers).
En los archivos compile.sh se encuentra el comando de compilación para máquina virtual (VM), macOs, y laboratorios de la universidad.

Aquí está el comando para realizar la ejecución del juego:

```bash
mpiexec -hostfile machines -np <procesos> ./lifeGame <ancho> <alto> <iteraciones> [step|auto] <salida.bmp> [static|dynamic <grainSize>]
# Distribución estática (modo automático)
mpiexec -hostfile machines -np 4 ./lifeGame 300 300 100 auto salida.bmp static
# Distribución estática (modo automático)
mpiexec -hostfile machines -np 4 ./lifeGame 300 300 100 step salida.bmp static
# Distribución dinámica con grano de 10 filas
mpiexec -hostfile machines -np 4 ./lifeGame 300 300 100 auto salida.bmp dynamic 10
```
---
Realizado por: Bruno Lozano Clemente
