Ниже приведен список изменений, которые необходимо внести в дистрибутив Jetpack перед установкой на Jetson, и список начальных конфигураций, которые необходимо настроить на Jetson после установки ОС.

# Модификации в Jetpack

## 1. Использование модификации Jetpack для платы Connect Tech Orbitty Carrier
Т.к. в аппарате используется плата-носитель Connect Tech Orbitty Carrier, на Jetson установить модифицированную версию Jetpack, поддерживающую эту плату. Инструкция по модификации и установки находится [здесь](http://connecttech.com/flashing-nvidia-jetson-tx2-tx1-module/). Непосредственно прошивку Jetson нужно выполнять после внесения остальных модификаций, описанных ниже.

## 2. Отключение serial console на UART0
Инструкция основана на [документации от Connect Tech](http://connecttech.com/resource-center/kdb347-reassigning-disable-serial-debug-connect-tech-tx1-carriers/) и [сообщении с топика на форуме Nvidia Jetson](https://devtalk.nvidia.com/default/topic/1025894/jetson-tx2/uart1-acts-as-default-debug-port-on-tx2-r28-1/post/5220368/#5220368).\
Отключение serial console UART0 необходимо, т.к. в аппарате для связи между Jetson и STM32 используются именно выводы UART0 на плате-носителе.\
\
**Шаг 1.** В файле _<install_dir>/64_TX2/Linux_for_Tegra/cti.conf.common_ (_install_dir_ - директория установки Jetpack на локальной машине) заменить строку\
```CMDLINE_ADD="console=ttyS0,115200n8 console=tty0 OS=l4t fbcon=map:0 net.ifnames=0";```
на строку\
```CMDLINE_ADD="console=ttyS2,115200n8 console=tty0 OS=l4t fbcon=map:0 net.ifnames=0";```\
\
**Шаг 2.** В файле _<install_dir>/64_TX2/Linux_for_Tegra/bootloader/tegra186-mb1-bct-misc-si-l4t.cfg_  заменить блок
```
##### debug variables #####
debug.enable_log = 1;
debug.uart_instance = 0;
```
на блок
```
##### debug variables #####
debug.enable_log = 1;
debug.uart_instance = 2;
```
По сути, здесь перекидываются отладочные сообщения с UART0 на UART2. Можно попробовать просто их отключить, установив ```debug.enable_log = 0;```\
\
**Шаг 3.** Необходимо изменить файл _<install_dir>/64_TX2/Linux_for_Tegra/kernel/dtb/tegra186-quill-p3310-1000-a00-00-base.dtb_\
Поскольку .dtb-файлы - бинарные, то необходимо сначала его декомпилировать - преобразовать в текстовый .dts-файл:
```
dtc -I dtb -O dts -o tegra186-quill-p3310-1000-a00-00-base.dts tegra186-quill-p3310-1000-a00-00-base.dtb
```
В полученном файле _tegra186-quill-p3310-1000-a00-00-base.dts_ необходимо внести изменения, описанные в пункте 2 [сообщения на форуме](https://devtalk.nvidia.com/default/topic/1025894/jetson-tx2/uart1-acts-as-default-debug-port-on-tx2-r28-1/post/5220368/#5220368).\
После внесения изменений нужно скомпилировать .dts-файл в .dtb-файл:
```
dtc -O dtb -o tegra186-quill-p3310-1000-a00-00-base.dtb tegra186-quill-p3310-1000-a00-00-base.dts
```

# Настройка Jetson после установки ОС

## 1. Настройка статического IP-адреса для подключения по Ethernet

Для самого простого варианта подключения по Ethernet необходимо настроить статический IP-адрес на интерфейсе _eth0_. Для этого необходимо добавить в файл _/etc/network/interfaces_ следующую конфигурацию:
```
auto eth0
iface eth0 inet static
address 10.0.0.1
netmask 255.255.255.0
gateway 10.0.0.1
```
Чтобы изменения вступили в силу, можно перезагрузить Jetson.
\
Инструкцию по подключению к Ethernet можно посмотреть [здесь](https://github.com/hidronautics/AUV/wiki/%D0%9F%D0%BE%D0%B4%D0%BA%D0%BB%D1%8E%D1%87%D0%B5%D0%BD%D0%B8%D0%B5-%D0%BA-Jetson-TX2).

## 2. Установка используемого ПО

Необходимо в первую очередь установить ROS Kinetic по [инструкции с официального сайта](http://wiki.ros.org/kinetic/Installation/Ubuntu). Если во время установки apt будет ругаться, что какие-либо пакеты не найдены в репозиториях, можно попробовать добавить в систему репозитории universe, multiverse и restricted:
```bash
sudo apt-add-repository universe
sudo apt-add-repository multiverse
sudo apt-add-repository restricted
sudo apt-get update
```
\
У нас также используется сервер nginx:
```bash
sudo apt-get install nginx-extras
```