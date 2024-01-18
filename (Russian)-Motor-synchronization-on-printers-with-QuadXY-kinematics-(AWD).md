Скрипт подстраивает положение вала на моторе X1/Y1 и с помощью акселерометра замеряет "удары" при подачи питания на мотор X/Y.

1. Установка скрипта на хост с Клиппером.

Создаем директорию  
`mkdir scripts`  
Копируем в нее файлы скрипта [motors_sync.py](https://github.com/altzbox/motors_sync/blob/main/motors_sync.py) и [motors_sync.sh](https://github.com/altzbox/motors_sync/blob/main/motors_sync.sh)   
В файле motors_sync.py в 8 строке `return np.sqrt(accel_x**2 + accel_y**2 + accel_z**2)` необходимо исключить ось акселерометра перпендикулярную земле, чтобы уменьшить уровень шумов акселерометра. Например, если перпендикулярна земле ось Z акселерометра, то строка должна выглядеть так `return np.sqrt(accel_x**2 + accel_y**2)`.   
В строке 10 укажите приблизительную магнитуду при синхронизированных ремнях. Это позволит ускорить процесс. 

Переходим в директорию scripts  
`cd scripts`  
Выдаем разрешение на запуск  
`chmod +x motors_sync.py`  
`chmod +x motors_sync.sh`  
Устанавливаем необходимые библиотеки  
`pip install subprocess os pandas numpy time`  

2. Установка макроса в Клиппер.   
Для запуска скрипта из Клиппера необходим G-Code Shell Command Extension который устанавливается через KIAUH из раздела Advanced.   
Копируем файл [motors_sync.cfg](https://github.com/altzbox/motors_sync/blob/main/motors_sync.cfg) в директорию с printer.cfg
Прописываем файл в printer.cfg  
`[include motors_sync.cfg]`  

3. Подключаем акселерометр как при измерении резонансов для инпут шейпера.

4. Синхронизация моторов.  
Запускаем макрос MOTORS_SYNC и ждем завершения процесса.  

Примечания.   
* Синхронизация происходит с точностью 1/16 шага.
* Чем сильнее рассинхронизированы моторы, тем дольше длится синхронизация. В худшем случае я тратил 4 минуты.  
* Макрос возможно запустить в начале печати во время нагрева стола. Для этого нужно изменить макрос паузы.   
`[gcode_macro PAUSE]`  
`rename_existing: BASE_PAUSE`  
`gcode:`  
    `    {% set sync_motors = params.SYNC_MOTORS|default(0)|int %}`  
    `    {% if sync_motors == 1 %}`   
    `        BASE_PAUSE`  
    `        MOTORS_SYNC`  
    `    {% else %}   `  
    `        Ваш gcode паузы  `  
    `        BASE_PAUSE  `  
    `    {% endif %}`   

А в начале макроса начала печати указать:   
`M140 S[bed_temperature_initial_layer_single] ;set bed temp`  
`G28`  
`PAUSE SYNC_MOTORS=1`  
`G28`  
`M190 S[bed_temperature_initial_layer_single] ; wait for bed temp to stabilize`  
Не включайте нагрев хотенда во время синхронизации. В моем случае при включении нагрева хотенда, уровень шумов акселерометра увеличивался.
