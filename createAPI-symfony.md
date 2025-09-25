# Pasos y requires para crear una API rest ful en Symfony

- Creamos la aplicación: `symfony new app_name`

----

- Añadir **ORM**: `composer require orm` -> doctrine/orm *(Object-Relational-Mapper for PHP)*

- Configurar el acceso a la base de datos y crear la BD (en este caso se ha optado por PostgreSQL)
  - En `.env` -> `DATABASE_URL="postgresql://postgres:1234@127.0.0.1:5432/productsdb?serverVersion=16&charset=utf8"`
  - `php bin/console doctrine:database:create`

----

- Añadir el bundle de `symfony/maker-bundle`:

  ```sh
  composer require maker --dev --> bundle: symfony/maker-bundle
  ```
  
  Este bundle sirve para generar rápidamente código boilerplate (código base repetitivo) que necesitas en un proyecto Symfony, como:

  - Controladores (make:controller)
  - Entidades Doctrine (make:entity)
  - Formularios (make:form)
  - Comandos de consola (make:command)
  - Tests (make:test)
  - Votantes de seguridad (make:voter)
  - Validadores personalizados (make:validator)

  Con MakerBundle evitas escribir manualmente ese código base y te facilita crear estos componentes con comandos simples en consola.
  Se usa principalmente en desarrollo para acelerar la escritura de código repetitivo y estructurado con buenas prácticas.
  En resumen, el MakerBundle es una herramienta oficial de Symfony que te ayuda a generar de forma rápida y organizada partes del código que la aplicación necesita, evitando trabajo manual y errores.

  ## Crear Entities

  - Ejemplo de uso: `php bin/console make:entity product`: crea la entidad *src/Entity/Product.php* y el repositorio *src/Repository/ProductRepository.php*.
  - Después nos ofrece la posibilidad de añadir más campos a la entidad desde la línea de comandos:

  ![make entity](maker-entity.png)

----

- Una vez generado todas las entidades, podremos proceder a crear la migración con: `php bin/console make:migration`.
- Y finalmente migrar las migraciones: `php bin/console doctrine:migrations:migrate`. Esto creara las tablas en la base de datos, y una nueva carpeta `src/migrations/` con la nueva migración.

---

## Crear Controllers

- `php bin/console make:controller Api\\Product`. En el caso de tener *Twig* instalado, generaría una plantilla asociada, y tendríamos que usar el parámatro `--no-template`.
- Ejemplo de obtener todos los productos:

```php
#[Route('/api/products', methods: ["GET"])]
    public function index(EntityManagerInterface $entityManager): JsonResponse
    {
        $products = $entityManager->getRepository(Product::class)->findAll();

        return $this->json([
            'status' => 'success',
            'code' => Response::HTTP_OK,
            'message' => 'Products retrieved successfully',
            'products' => $products,
        ]);
    }
```

Usaremos (inyectaremos) el ***EntityManagerInterface***. Es la interfaz que te permite realizar consultas, persistir y gestionar entidades, funcionando como un intermediario entre tu aplicación y la base de datos. Es inyectado en el controlador para acceder a estas operaciones de forma sencilla.

----

## Carga de datos de prueba

- Usaremos la carga de datos de prueba (fixtures) en la base de datos usando Doctrine ORM con: `composer require orm-fixtures --dev`.
- Este bundle te permite crear clases PHP en las que defines objetos de entidad y los persistes con Doctrine:

```php
<?php

namespace App\DataFixtures;

use App\Entity\Product;
use DateTime;
use Doctrine\Bundle\FixturesBundle\Fixture;
use Doctrine\Persistence\ObjectManager;

class AppFixtures extends Fixture
{
    public function load(ObjectManager $manager): void
    {
        $product = new Product();
        $product->setName("Product 1");
        $product->setSize(42);
        $product->setPublishedOn(new Datetime('now'));

        $manager->persist($product);
        $manager->flush();

        $product = new Product();
        $product->setName("Product 2");
        $product->setSize(120);
        $product->setPublishedOn(new Datetime('2025-06-15'));

        $manager->persist($product);
        $manager->flush();
    }
}
```

- Luego, con un comando (`php bin/console doctrine:fixtures:load`), se cargan esos datos en la base de datos automáticamente. **Warning: borrará todos los datos de las tablas. Si solo queremos agragar los datos, añadiremos `--apend`: `php bin/console doctrine:fixtures:load --apend`.
-  Ahora aunque hagamos una llamada al endpoint para obtener los productos, todovía no mostrará los productos, ya que, Simfony no sabe como transformar el objeto producto a un json. Necesitamos serializer.

## Serializer

- Instalaremos el pack completo: `composer require symfony/serializer-pack`.
