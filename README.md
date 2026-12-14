# Control de computadoras del laboratorio (C++)

## Descripción del caso

El laboratorio de informática del Centro Educativo Los Sabios controla sus computadoras en un cuaderno y a veces asigna equipos ocupados o dañados. Este programa de consola usa la clase `Computadora` para registrar los equipos y controlar su uso.

## Datos de entrada

- Cantidad de equipos (mínimo 3).
- Código (único), marca y memoria RAM (mayor que cero) de cada equipo.
- Opciones del menú y número del equipo.

## Proceso

1. Cada equipo se crea disponible y sin daños, y se guarda en un `vector<Computadora>` con `push_back()`.
2. Solo se asigna un equipo disponible y sin daños.
3. Solo se libera un equipo ocupado y solo se repara un equipo dañado.
4. Los atributos son privados y se acceden mediante métodos.

## Salida

Información de cada equipo (código, marca, RAM, estado y daño) y mensajes que indican si cada operación se realizó o por qué no.

## Compilación y ejecución

```bash
g++ -std=c++11 main.cpp -o laboratorio
./laboratorio
```

## Capturas de pantalla
![Registro de equipos](registro.png)

![Menú y operaciones](operaciones.png)
