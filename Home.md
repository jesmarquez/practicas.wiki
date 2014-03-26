# Aplicación Web Práctica profesional UAO para Symfony 2.3.x

# Instalación

El siguiente listado resume todos los pasos necesarios:

1. mkdir practicas
1. git clone git://github.com/jesmarquez/practicas.git practicas
### Cloning into 'practest'...
### remote: Reusing existing pack: 4008, done.
remote: Total 4008 (delta 0), reused 0 (delta 0)
Receiving objects: 100% (4008/4008), 1.94 MiB | 975 KiB/s, done.
Resolving deltas: 100% (2530/2530), done.
1. cd practicas
1. curl -s https://getcomposer.org/installer | php (esta es la forma recomendada de instalar Composer. Si tienes problemas, utiliza alguna de las alternativas explicadas en la documentación de Composer)
1. php composer.phar install
1. chmod -R 777 app/cache app/logs (lee la sección Setting up Permissions para hacer esto de forma más elegante)
Configura bien tu servidor web
