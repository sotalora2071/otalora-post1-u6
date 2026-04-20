# refactoring-lab — Post-Contenido 1 Unidad 6

Refactorización de un God Object aplicando el Principio de Responsabilidad Única (SRP).

## Antipatrón identificado: God Object
La clase `GestorBiblioteca` concentraba 4 responsabilidades distintas en una sola clase,
violando el SRP. Tenía 4 razones para cambiar:

1. Gestión del catálogo de libros (agregar, buscar, listar)
2. Gestión de socios (registrar, validar, buscar)
3. Gestión de préstamos (prestar, devolver)
4. Generación de reportes del sistema

## Patrón aplicado: SRP (Single Responsibility Principle)
Cada clase tiene una única razón para cambiar.

## Clases resultantes
- `CatalogoLibros` — gestiona el catálogo de libros
- `RegistroSocios` — gestiona el registro de socios
- `ServicioPrestamos` — gestiona préstamos (inyección por constructor)
- `GeneradorReportes` — genera reportes (inyección por constructor)
- `Libro` — clase de dominio
- `Socio` — clase de dominio

## Cómo ejecutar
mvn compile && mvn exec:java
