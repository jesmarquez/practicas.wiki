# Aplicación Web Práctica profesional UAO para Symfony 2.3.x

# Instalación

El siguiente listado resume todos los pasos necesarios:

1. mkdir practicas
1. git clone git://github.com/jesmarquez/practicas.git practicas
1. cd cupon
1. curl -s https://getcomposer.org/installer | php (esta es la forma recomendada de instalar Composer. Si tienes problemas, utiliza alguna de las alternativas explicadas en la documentación de Composer)
1. php composer.phar install
1. chmod -R 777 app/cache app/logs (lee la sección Setting up Permissions para hacer esto de forma más elegante)
Configura bien tu servidor web