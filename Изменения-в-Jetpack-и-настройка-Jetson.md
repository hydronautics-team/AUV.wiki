Ниже приведен список изменений, которые необходимо внести в дистрибутив Jetpack перед установкой на Jetson, и список начальных конфигураций, которые необходимо настроить на Jetson после установки ОС.

# Модификации в Jetpack

## 1. Использование модификации Jetpack для платы Connect Tech Orbitty Carrier
Т.к. в аппарате используется плата-носитель Connect Tech Orbitty Carrier, на Jetson установить модифицированную версию Jetpack, поддерживающую эту плату. Инструкция по модификации и установки находится [здесь](http://connecttech.com/flashing-nvidia-jetson-tx2-tx1-module/). Непосредственно прошивку Jetson нужно выполнять после внесения остальных модификаций, описанных ниже.

## 2. Отключение serial console на UART0
Инструкция основана на [документации от Connect Tech](http://connecttech.com/resource-center/kdb347-reassigning-disable-serial-debug-connect-tech-tx1-carriers/) и [сообщении с топика на форуме Nvidia Jetson](https://devtalk.nvidia.com/default/topic/1025894/jetson-tx2/uart1-acts-as-default-debug-port-on-tx2-r28-1/post/5220368/#5220368).\
Отключение serial console UART0 необходимо, т.к. в аппарате для связи между Jetson и STM32 используются именно выводы UART0 на плате-носителе.