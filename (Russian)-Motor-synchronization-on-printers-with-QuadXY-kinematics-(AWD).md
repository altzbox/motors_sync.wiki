Скрипт подстраивает положение вала на моторе X1/Y1 и с помощью акселерометра замеряет "удары" при подачи питания на мотор X/Y.

1. Установка скрипта на хост с Клиппером.

Создаем директорию  
`mkdir scripts`  
Копируем в нее файлы скрипта [motors_sync.py](https://github.com/altzbox/motors_sync/blob/main/motors_sync.py) и [motors_sync.sh](https://github.com/altzbox/motors_sync/blob/main/motors_sync.sh)   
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
* Для сокращения времени возможно указать HOLD_CURRENT, увеличть таймаут, а в макросе окончания печати не отключать все моторы командой M84, а отключить только моторы Z `SET_STEPPER_ENABLE STEPPER=stepper_z ENABLE=0` и экструдера `SET_STEPPER_ENABLE STEPPER=extruder ENABLE=0`, чтобы в моменты простоя положение валов не изменялось. В этом случае повторная синхронизация при начале следующей печати не понадобится.
* Перед отключением принтера рекомендую парковать печатную голову в центре стола. Для этого есть макрос MOVE_TO_CENTER.




