Para mejorar la mantenibilidad, limpieza y adaptabilidad de FluentPDO a estándares modernos (PHP 8.x), he identificado varias áreas de mejora. Aquí tienes una propuesta estructurada por
  niveles de impacto:

  1. Modernización de Sintaxis (PHP 8.1+)
  El proyecto actualmente soporta PHP 7.1+, lo que limita el uso de características que harían el código mucho más conciso:

   * Constructor Property Promotion: En clases como Structure, Literal o Query, podrías reducir drásticamente el código repetitivo.
   * Readonly Properties: Para clases de configuración o valores inmutables (como Literal), usar readonly asegura que el estado no cambie accidentalmente.
   * Enums para Cláusulas y Tipos de Join: En lugar de usar strings como 'LEFT JOIN', 'INNER JOIN', etc., usar Enums proporcionaría seguridad de tipos y mejor autocompletado.
   * Match Expression: Reemplazar el switch en Utilities::stringToNumeric y Utilities::convertValue por match, que es más seguro y expresivo.

  2. Adiós a la "Magia" (__call)
  La clase Common.php utiliza el método mágico __call para manejar leftJoin, orderBy, limit, etc.
   * Problema: Esto rompe el autocompletado en los IDEs (a menos que uses @method en el PHPDoc, lo cual es redundante y propenso a errores) y dificulta el rastreo estático de código
     (Static Analysis con PHPStan o Psalm).
   * Sugerencia: Implementar métodos explícitos. Si quieres evitar repetir código, puedes usar Traits (ej. JoinableTrait, OrderableTrait) para agrupar estas funcionalidades.

  3. Desacoplamiento de Responsabilidades (SRP)
  Actualmente, las clases Base y Common tienen demasiadas responsabilidades (construcción de SQL, ejecución de PDO, manejo de parámetros, debugging, lógica de joins).

   * Extractor de Joins: Mover la lógica de "Smart Join" de Common.php a una clase especializada (ej. JoinResolver). Esto facilitaría testear los joins sin necesidad de un objeto Query
     completo.
   * SQL Formatter: La lógica de formateo en Utilities::formatQuery y Regex.php podría vivir en una clase dedicada a la presentación del SQL, separándola de la lógica de construcción.
   * Grammar/Dialect: FluentPDO asume mayoritariamente sintaxis MySQL (ej. ON DUPLICATE KEY UPDATE, LIMIT/OFFSET). Podrías implementar una interfaz Grammar para soportar mejor otros
     motores (PostgreSQL, SQLite, SQL Server) de forma limpia.

  4. Gestión de Excepciones Específicas
  El proyecto usa una clase genérica Exception.php. 
   * Sugerencia: Crear una jerarquía de excepciones para permitir al desarrollador capturar errores específicos:
       * MissingWhereClauseException (para Updates/Deletes peligrosos).
       * TableNotFoundException.
       * InvalidParameterException.

  5. Inyección de Dependencias y Testing
   * Inyección de Regex: Actualmente, casi todas las clases instancian new Regex(). Sería mejor inyectarlo o usar una instancia única (Singleton o vía el objeto Query) para reducir la
     sobrecarga de memoria.
   * Mocks de PDO: Las pruebas actuales parecen depender de una base de datos real (fluentdb.sql). Refactorizar para permitir inyectar un "Query Executor" facilitaría las pruebas
     unitarias puras sin necesidad de una conexión activa.

  Ejemplo de Refactorización Sugerida (Concepto)

  Antes (Structure.php):

   1 class Structure {
   2     private $primaryKey;
   3     private $foreignKey;
   4     function __construct($primaryKey = 'id', $foreignKey = '%s_id') {
   5         $this->primaryKey = $primaryKey;
   6         $this->foreignKey = $foreignKey;
   7     }
   8 }

  Después (PHP 8.2):

    1 declare(strict_types=1);
    2
    3 namespace Envms\FluentPDO;
    4
    5 class Structure 
    6 {
    7     public function __construct(
    8         public readonly string $primaryKey = 'id',
    9         public readonly string $foreignKey = '%s_id',
   10     ) {}
   11
   12     public function getPrimaryKey(string $table): string 
   13     {
   14         return sprintf($this->primaryKey, $table);
   15     }
   16 }

  6. Análisis Estático y Estilo
   * PHPStan/Psalm: Integrar estas herramientas al nivel máximo (nivel 8 o 9) para detectar errores de tipos latentes.
   * PHP-CS-Fixer: Configurar un estándar estricto (como PER-CS 2.0 o PSR-12) para que el estilo de código sea consistente automáticamente.

  ¿Te gustaría que profundicemos en alguna de estas áreas o que apliquemos alguna refactorización específica a un archivo?
