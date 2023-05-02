Pasos que he llevado a cabo para que todo me vaya bien:
- Me he descargado el laravel-docker base.
- He ejecutado los comandos necesarios que indica el README.md
-----
Notas
- En el paso `Start docker daemon`:
  - Abre la terminal
  - Inicia el servicio de Docker con el siguiente comando:  
    `sudo service docker start`  
    Si el servicio ya está en ejecución, se mostrará un mensaje indicando que el servicio ya está activo.
  -  Verifica el estado del servicio Docker para asegurarte de que esté en ejecución con el siguiente comando:  
     `sudo service docker status`  
     Si el servicio está en ejecución, se mostrará un mensaje que indica "active (running)".
-----
- Después de terminar los pasos del README.md:
  - En `/var/www/html` ejecutar `git init`.
  - Crear repositorio en github.
  - `git remote add origin <git@...>` -> url del repositorio que hemos creado en github. 
  - Comprobar el cambio con `git remote -v`
  - git config --global user.email "emailquesea"
  - git config --global user.name "namequesea"
_Aquí no va a dejar hacer push porque no hay claves para el repo en github._
  - Ejecutar `ssh-keygen -t ed25519 -C "emailquesea"`
  - `ssh-add ~/.ssh/id_ed25519` (sustituir id_ed25519 con la que te haya generado).
  - Copiar clave pública ejecutando `cat ~/.ssh/id_ed25519.pub` (sustituyendo como en el paso anterior).
  - Ir a `settings`->`SSH and GPG keys`->`New SSH key` y copiarlo en el apartado `key`. Ponerle nombre y añadir.
  - Ejecutar `git add -A`, `git commit -m "Initial commit"` y `git push origin master`.

Ahora toca instalar grumphp:
- Dentro del docker instalar:
  - [GrumPHP with dependencies](https://github.com/phpro/grumphp)
  - [Phpcs](https://github.com/phpro/grumphp/blob/master/doc/tasks/phpcs.md)
  - [Phpmd](https://github.com/phpro/grumphp/blob/master/doc/tasks/phpmd.md)
  - [Phpunit](https://github.com/phpro/grumphp/blob/master/doc/tasks/phpunit.md)
  - [PHPLint](https://github.com/phpro/grumphp/blob/master/doc/tasks/phplint.md) (De momento no)
- Copiar este bloque en el archivo `grumphp.yml` generado
 - Si no deja ejecutar `sudo chmod 777 grumphp.yml`.
```
grumphp:
  tasks:
    phpunit:
      config_file: ~
      testsuite: ~
      group: []
      exclude_group: []
      always_execute: false
      order: null
    phpmd:
      whitelist_patterns: [ ]
      exclude: [ ]
      report_format: text
      ruleset: [ 'ruleset.xml' ]
      triggered_by: [ 'php' ]
    phpcs:
      standard: [PSR12]
      severity: ~
      error_severity: ~
      warning_severity: ~
      tab_width: ~
      report: full
      report_width: ~
      whitelist_patterns: [ ]
      encoding: ~
      ignore_patterns: [ ]
      sniffs: [ ]
      triggered_by: [ php ]
      exclude: [ ]
      show_sniffs_error_path: true
```
- Copiar el siguiente bloque en un archivo llamado `ruleset.xml` al mismo nivel que `grumphp.yml`
```
<?xml version="1.0"?>
<ruleset name="Verso PHPMD rulesets"
         xmlns="http://pmd.sf.net/ruleset/1.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://pmd.sf.net/ruleset/1.0.0 http://pmd.sf.net/ruleset_xml_schema.xsd"
         xsi:noNamespaceSchemaLocation="http://pmd.sf.net/ruleset_xml_schema.xsd">
    <description>
        PHPMD rulesets
    </description>

    <rule ref="rulesets/cleancode.xml">
        <exclude name="StaticAccess"/>
    </rule>
    <rule ref="rulesets/codesize.xml"/>
    <rule ref="rulesets/naming.xml">
        <exclude name="LongVariable"/>
    </rule>

    <rule ref="rulesets/cleancode.xml/StaticAccess" >
        <properties>
            <property name="exceptions">
                <value>
                    \Mockery,
                </value>
            </property>
        </properties>
    </rule>

    <rule ref="rulesets/naming.xml/LongVariable" >
        <properties>
            <property name="maximum" value="40"/>
        </properties>
    </rule>
</ruleset>
```
