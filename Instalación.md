# Aplicación Web Práctica profesional UAO para Symfony 2.3.x

###  Instalación

El siguiente listado resume todos los pasos necesarios:

1. mkdir practicas
1. git clone git://github.com/jesmarquez/practicas.git practicas
1. cd practicas
1. curl -s https://getcomposer.org/installer | php (esta es la forma recomendada de instalar Composer. Si tienes problemas, utiliza alguna de las alternativas explicadas en la documentación de Composer)
1. composer install
1. php app/console cache:clear --env=prod --no-debug
1. php app/console assetic:dump --env=prod --no-debug
1. chmod -R 777 app/cache app/logs
1. chmod -R 777 web/uploads

Para la generación de la base de datos:
1. php app/console doctrine:database:create
1. php app/console doctrine:schema:create
 
Configura bien tu servidor web