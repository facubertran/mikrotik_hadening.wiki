
## 3.26.43
- [#1543204136](https://crenein-company.monday.com/boards/812867953/pulses/1543204136): Validación del formato de importe del importador


## 3.26.42
- corrección de etiqueta de conexión a través de tareas #1554775684
- correcion de validacion de limite de licencia #1566649462


## 3.26.41 
- [#1559601252](https://crenein-company.monday.com/boards/812867953/pulses/1559601252): Mejorar prueba de configuración pasarela de pago Siro.
- [#1531408624](https://crenein-company.monday.com/boards/812867953/pulses/1531408624): Agregar al log de error cuando no se genera link de Siro.


----------
# 10-08-2021


## 3.26.40 (release)
- nueva lógica registro de consumo de trafico
    - actualizan cada 30 minutos
    - registra consumo desde que se activa
    - reset de registro de consumo en la tabla de conexiones generales (masivo)
    - funcionalidad marcada como nueva (beta)
- nuevas condiciones en la tareas para controlar consumo de trafico de conexiones


    1. pull master
    2. migrations
    3. composer install
    4. commands de update
    5. command post update
      5.1 bin/cake ScriptsPostUpdateCtrl -a run -v add_crons_update_control_queue_traffic -d local1
