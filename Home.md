# # Aplicación Web Práctica profesional UAO para Symfony 2.3.x

Instalación

En el libro Desarrollo web ágil con Symfony2 se expica detalladamente cómo instalar bien Symfony2 y la aplicación Cupon. El siguiente listado resume todos los pasos necesarios:

mkdir cupon
git clone git://github.com/javiereguiluz/Cupon.git cupon
cd cupon
curl -s https://getcomposer.org/installer | php (esta es la forma recomendada de instalar Composer. Si tienes problemas, utiliza alguna de las alternativas explicadas en la documentación de Composer)
php composer.phar install
chmod -R 777 app/cache app/logs (lee la sección Setting up Permissions para hacer esto de forma más elegante)
Configura bien tu servidor web
