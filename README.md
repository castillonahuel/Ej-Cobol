# PROG0010: Reporte de empleados en COBOL

Programa batch en COBOL (orientado a mainframe IBM) que lee un archivo secuencial de empleados y genera un reporte impreso con encabezados, una línea de detalle por empleado y totales al final.

Es un ejercicio práctico del curso de Desarrollador COBOL (Udemy), que estoy cursando.

## Qué hace

1. Abre el archivo de entrada `EMPLEADOS` y el archivo de salida `REPORTE`.
2. Imprime el encabezado: nombre del centro, fecha (recibida por parámetro), título del reporte y número de página.
3. Lee los empleados uno por uno y, por cada uno, imprime una línea de detalle (número, nombre, status, departamento, puesto y salario).
4. Cuenta los empleados leídos e impresos y acumula la suma de salarios.
5. Al llegar al fin del archivo imprime los totales:
   - Total de empleados leídos
   - Total de empleados impresos
   - Suma total de salarios

## Conceptos de COBOL que aplica

- Las cuatro divisiones: `IDENTIFICATION`, `ENVIRONMENT`, `DATA` y `PROCEDURE`.
- Archivos secuenciales de entrada y salida (`SELECT ... ASSIGN`, `FD`, `OPEN`, `READ ... INTO`, `WRITE ... FROM`, `CLOSE`).
- `WORKING-STORAGE` con estructuras de registro, contadores y acumuladores.
- Campos editados para el reporte (`ZZZZ9`, `Z,ZZZ,ZZ9.99`, `$$$,$$$,$$9.99`).
- Paso de parámetros mediante `LINKAGE SECTION` y `PROCEDURE DIVISION USING`.

## Estructura del archivo de entrada

Registro de longitud fija de 50 caracteres:

| Campo | Posición | Formato | Descripción |
|---|---|---|---|
| Número de empleado | 1–5 | `9(05)` | Identificador numérico |
| Nombre | 6–35 | `X(30)` | Nombre completo |
| Status | 36 | `9(01)` | Código de status |
| Departamento | 37–39 | `9(03)` | Código de departamento |
| Puesto | 40–41 | `9(02)` | Código de puesto |
| Salario | 42–50 | `9(07)V99` | Salario con 2 decimales implícitos (sin punto) |

### Ejemplo de entrada

```
00001GARCIA JUAN                   101005015000000
00002LOPEZ MARIA                   102003012550050
00003PEREZ CARLOS                  201007020000000
```

Con este ejemplo, los totales del reporte deben ser:

- Total de empleados leídos: 3
- Total de empleados impresos: 3
- Suma total de salarios: 475,500.50

## Parámetro de entrada

El programa se ejecuta como subprograma y recibe la fecha en `LK-FECHA`: 2 bytes sin uso, seguidos de día (2), mes (2) y año (4).

## Archivos (nombres de DD)

| Archivo lógico | DD |
|---|---|
| `EMPLEADOS` (entrada) | `EMPLEADO` |
| `REPORTE` (salida) | `REPORTE` |

## Estado y próximos pasos

Es un ejercicio de aprendizaje, no un sistema de producción. Estoy trabajando en:

- [ ] Reescribirlo con programación estructurada (`PERFORM UNTIL` y párrafos separados) en lugar de `GO TO`.
- [ ] Control de saltos de página.
- [ ] Practicar archivos indexados, tablas internas y `SORT`.

## Autor

Nahuel Castillo: [LinkedIn](https://www.linkedin.com/in/nahuelfercastillo/)
