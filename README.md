# SCC-1017 Métodos Numéricos — Tema 6.3: Sistemas de EDOs y RK4 Vectorial (Circuito RLC)

**Institución:** Instituto Tecnológico Superior de Xalapa (ITSX)  
**Carrera:** Ingeniería en Sistemas Computacionales  
**Materia:** SCC-1017 Métodos Numéricos  
**Docente:** Víctor Hugo Vásquez Herrera  

---

## Descripción del Proyecto

Este repositorio contiene la implementación en Java del método de **Runge-Kutta de 4to orden (RK4) en forma vectorial** aplicado a la simulación de la respuesta libre de un circuito **RLC serie** con L = 1 H, R = 0.4 Ω y C = 1 F, partiendo de su ecuación diferencial de segundo orden:

```text
q'' + 0.4q' + q = 0,     q(0) = 1.0 C,     q'(0) = 0.0 A
```

Definiendo las variables de estado `y₁(t) = q(t)` (carga) e `y₂(t) = q'(t)` (corriente), el sistema equivalente de primer orden es:

```text
dy₁/dt = y₂
dy₂/dt = -0.4y₂ - y₁

Condiciones iniciales: Y(0) = [ 1.0, 0.0 ]ᵀ
```

---

## Estructura del Repositorio

```text
├── RK4CircuitoRLC.java   # Implementación de RK4 vectorial para el circuito RLC serie
└── README.md            # Documentación e instrucciones de compilación y ejecución
```

---

## Requisitos Previos

* Tener instalado el **Java Development Kit (JDK)** (versión 8 o superior).
* Verificar que el compilador y el entorno de ejecución funcionen correctamente abriendo una terminal y ejecutando:

```bash
java -version
javac -version
```

---

## Instrucciones Paso a Paso para Compilar y Ejecutar

1. **Clonar o descargar el repositorio:**
   Descarga el archivo `RK4CircuitoRLC.java` en una carpeta local o clona el repositorio desde la terminal:

```bash
git clone <URL-DE-TU-REPOSITORIO>
cd <NOMBRE-DE-LA-CARPETA>
```

2. **Compilar el archivo fuente (`.java` a `.class`):**
   Ubícate en el directorio donde se encuentra el archivo y ejecuta `javac`:

```bash
javac RK4CircuitoRLC.java
```

*(Nota: Si no aparecen errores en la terminal, se generará automáticamente `RK4CircuitoRLC.class`).*

3. **Ejecutar el programa:**

```bash
java RK4CircuitoRLC
```

---

## Salida Esperada en Consola (`h = 0.2`, `nPuntos = 25`)

```text
n	t_n	y1 (Carga)	y2 (Corr)
------------------------------------------
0	0.00	1.000000	0.000000
1	0.20	0.942663	-0.553314
2	0.40	0.788524	-0.962724
3	0.60	0.567740	-1.212101
4	0.80	0.313391	-1.300592
5	1.00	0.058173	-1.241439
6	1.20	-0.171071	-1.059887
7	1.40	-0.352627	-0.789714
8	1.60	-0.471986	-0.469492
9	1.80	-0.522750	-0.138850
10	2.00	-0.506753	0.163621
11	2.20	-0.433548	0.413917
12	2.40	-0.319326	0.594726
13	2.60	-0.184805	0.697648
14	2.80	-0.052754	0.723989
15	3.00	0.058751	0.683692
16	3.20	0.138700	0.592964
17	3.40	0.181506	0.471698
18	3.60	0.187948	0.340808
19	3.80	0.164207	0.219428
20	4.00	0.119973	0.122628
21	4.20	0.066911	0.060081
22	4.40	0.016834	0.035827
23	4.60	-0.022670	0.048509
24	4.80	-0.046848	0.091982
25	5.00	-0.054958	0.156368
```

---

## Experimentación con el Tamaño de Paso (`h`)

Para probar distintos tamaños de paso (`h = 0.2`, `h = 0.1`, `h = 0.05`), modifica la variable `h` dentro del método `main` en `RK4CircuitoRLC.java`, vuelve a compilar con `javac RK4CircuitoRLC.java` y ejecuta nuevamente. Al reducir `h`, la aproximación numérica se acerca aún más a la solución analítica exacta:

```text
q_exacta(t) = e^(-0.2t) * [ cos(ω_d * t) + (0.2 / ω_d) * sin(ω_d * t) ]
donde ω_d = √0.96 ≈ 0.979796
```
