# Instalación

## Método A: Usando Docker

1. Windows: https://docs.docker.com/docker-for-windows/install/
2. Mac: https://docs.docker.com/docker-for-mac/install/
3. Linux (Ubuntu): https://cwiki.apache.org/confluence/pages/viewpage.action?pageId=94798094
4. Bajar repo del taller: https://github.com/willywg/taller-dev-fest y sobre la carpeta ejecutar `docker-compose build`

## Método B: De manera nativa

1. Para todos los SO, tener instalado Node.js: https://nodejs.org/en/
2. Windows - Opción 1 (corta): https://tubemint.com/how-to-install-ruby-on-rails-on-windows-10/ 
3. Windows - Opción 2 (larga, recomendada):https://gorails.com/setup/windows/10 (Instalar solo hasta Rails)
4. Linux:  https://gorails.com/setup/ubuntu/19.04 (Instalar solo hasta Rails)
5. Mac: https://gorails.com/setup/osx/10.14-mojave (Instalar solo hasta Rails)





3. Correr el comando para crear contenedor: docker-compose build

4. Ingresar al contendor: docker-compose run --rm rails bash

5. Crear Rails app: rails new . [Explicar estructura de directorios de rails y el Gemfile. Correr consola de Rails]

6. Levantar rails: docker-compose up y cargarlo en navegador: http://localhost:3000/

# Proyecto Catalogo de Productos

1. Crear el Scaffold para Product que contendra los campos: name (string), description (text), active (boolean) [Uso de generadores, migraciones, modelos (ORM, ActiveRecord), controladores (Rutas, REST, CRUD, JSON), Vistas (eRB, Helpers)]

rails g scaffold product name:string body:text active:boolean

a. Explicar la creacion de recursos que genero el scaffold
b. Ingresar a config/routes.rb y explicar que es un resource y como se manejan las rutas con REST
c. Abrir el ProductController y explicar como se relaciona con routes
d. Abrir el Product Model y las migraciones. Explicar que el Product mapea la tabla products de nuestro gestor de DB. Explicar database.yml y los Gestores soportados, ademas de los entornos de Desarrollo.
e. Exolicar el uso del CRUD /products  en base a los logs de Rails
f. Mostrar en consola el uso de CRUD para modelo Product y creacion masiva de productos. Ademas mostrar where

2. Validaciones: Validar campo Name no vacio.  validates :name, presence: true
3. Creacion de migraciones para gregarle un Precio y Categoria al producto. Explicar Strong Params


Si da el tiempo:

1. Uso de Condicionales para filtrar Productos por active. Se usan if sobre el query string state para listar, todos, activos, inactivos
2. Se crean links en index.html.erb Todos | Activos | Inactivos
3. Skinny Controllers - Fat Models. Moviendo la logica al modelo con scopes

Nots: https://gorails.com/setup/windows/10
