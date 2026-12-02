# Arch Linux на программном RAID1: ставлю вручную, загружаюсь и в BIOS, и в UEFI, и переживаю отказ диска

В этом отчёте я рассказываю, как установила Arch Linux без `archinstall` на зеркало из двух дисков (mdadm RAID1), настроила загрузку и в Legacy BIOS, и в UEFI, а потом по очереди «выдернула» каждый диск, чтобы проверить, что система действительно живёт на одном. По отчёту установку можно повторить с нуля: команды и скриншоты идут в том порядке, в котором я их выполняла.

## Содержание

1. [Стенд](#1-стенд)
2. [Что я задумала: схема разметки](#2-что-я-задумала-схема-разметки)
3. [Установка шаг за шагом](#3-установка-шаг-за-шагом)
4. [Переезд на UEFI](#4-переезд-на-uefi)
5. [Доказательство, что грузимся через UEFI](#5-доказательство-что-грузимся-через-uefi)
6. [Настройка GRUB под RAID](#6-настройка-grub-под-raid)
7. [Главное: ломаю диски и смотрю, что будет](#7-главное-ломаю-диски-и-смотрю-что-будет)
8. [Грабли, на которые я наступила](#8-грабли-на-которые-я-наступила)
9. [Что бы я доработала](#9-что-бы-я-доработала)
10. [Шпаргалка со всеми командами](#10-шпаргалка-со-всеми-командами)

## 1. Стенд

Виртуальную машину я подняла на своём компьютере в VirtualBox.

| Параметр | Значение |
|---|---|
| Гипервизор | VirtualBox (localhost) |
| Образ | `archlinux-2026.11.01-x86_64.iso` |
| Диски | 2 × 25 ГБ, SATA, динамические VDI (`ArchLinux.vdi`, `ArchLinux_1.vdi`) |
| Чипсет | PIIX3 |
| Сеть | NAT (`enp0s3`, 10.0.2.15) |

Сначала ВМ работала в режиме Legacy BIOS, а когда всё установилось, я включила галочку **UEFI** (*Настройки → Система → Расширенные*) и доделала загрузчик уже под него.

![Два диска в настройках ВМ](screenshots/32.png)
![Галочка UEFI](screenshots/25.png)

## 2. Что я задумала: схема разметки

Оба диска размечены одинаково, таблица GPT:

| Раздел | Размер | Тип | Зачем |
|---|---|---|---|
| `sdX1` | 1 МиБ | BIOS boot | сюда GRUB кладёт свой `core.img` для Legacy BIOS |
| `sdX2` | 1 ГиБ | EFI System | ESP (FAT32), на первом диске смонтирован в `/boot`, копия на втором |
| `sdX3` | ~24 ГиБ | Linux RAID | участники массива `/dev/md0` |

Главная мысль, на которой всё держится: **прошивка UEFI не умеет читать ESP, если на нём метаданные mdraid**. Поэтому ESP я оставила обычным FAT32 на каждом диске, вне RAID, а копию на втором диске синхронизирую руками. Корень `/` живёт на ext4 поверх `/dev/md0`.

![Разметка sda в cfdisk](screenshots/04.png)

Второй диск я разметила так же через `cfdisk`. Клонировать таблицу `sfdisk`-ом не стала: он копирует и GUID разделов, а у двух ESP они должны отличаться (это хорошо видно в выводе `efibootmgr` ниже).

## 3. Установка шаг за шагом

Загружаюсь с ISO, дальше всё делаю под `root`.

### 3.1. Проверяю сеть

```bash
ip a
ping -c 3 archlinux.org
```

Пакеты качаются из интернета, поэтому сначала убеждаюсь, что он есть.

![Сеть работает](screenshots/09.png)

### 3.2. Размечаю диски

```bash
cfdisk /dev/sda     # GPT: 1M BIOS boot, 1G EFI System, остальное Linux RAID
cfdisk /dev/sdb     # то же самое
```

### 3.3. Собираю массив

```bash
mdadm --create --verbose /dev/md0 --level=1 --raid-devices=2 /dev/sda3 /dev/sdb3
cat /proc/mdstat
```

mdadm предложил включить write-intent bitmap, я согласилась: потом, когда диск вернётся в массив, пересинхронизироваться будут только изменившиеся блоки, а не весь диск. Ещё он предупредил, что метаданные лежат в начале устройства и это может не подойти для `/boot`, но у меня `/boot` вынесен на отдельный ESP, так что меня это не касается.

![mdadm --create](screenshots/05.png)

Сразу видно, что массив поднялся и идёт первая синхронизация:

![resync](screenshots/06.png)

### 3.4. Файловые системы

```bash
mkfs.fat -F32 /dev/sda2
mkfs.fat -F32 /dev/sdb2
mkfs.ext4 /dev/md0
```

![mkfs](screenshots/07.png)

### 3.5. Монтирую и ставлю базовую систему

```bash
mount /dev/md0 /mnt
mkdir /mnt/boot
mount /dev/sda2 /mnt/boot
pacstrap /mnt base linux linux-firmware mdadm efibootmgr dosfstools grub
```

Заодно в список пакетов я сразу положила `mdadm`, `efibootmgr`, `dosfstools` и `grub`: без них ни массив, ни загрузчик настроить не получится.

![pacstrap](screenshots/08.png)

### 3.6. fstab и chroot

```bash
genfstab -U /mnt >> /mnt/etc/fstab
arch-chroot /mnt
```

![genfstab](screenshots/10.png)

### 3.7. Учу initramfs собирать массив

Внутри chroot:

```bash
mdadm --detail --scan >> /etc/mdadm.conf
pacman -S nano
nano /etc/mkinitcpio.conf
```

`sudo` в chroot, кстати, нет (я попробовала и получила `command not found`), а `nano` в базовую установку не входит, поэтому я поставила его обычным `pacman -S nano`.

![Ставлю nano](screenshots/12.png)

В `HOOKS` добавляю `mdadm_udev` перед `filesystems`. Без него ядро при старте не соберёт массив и не найдёт корень:

```
HOOKS=(base udev systemd autodetect microcode modconf kms keyboard sd-vconsole block mdadm_udev filesystems fsck)
```

![HOOKS](screenshots/14.png)

И пересобираю образ:

```bash
mkinitcpio -P
```

В выводе видно хук `mdadm_udev` и строку, что будет использоваться мой `/etc/mdadm.conf`. Предупреждение про `/etc/vconsole.conf` ни на что не влияет.

![mkinitcpio -P](screenshots/17.png)

### 3.8. Загрузчик для Legacy BIOS

Ставлю GRUB на оба диска, чтобы можно было загрузиться с любого:

```bash
grub-install --target=i386-pc /dev/sda
grub-install --target=i386-pc /dev/sdb
grub-mkconfig -o /boot/grub/grub.cfg
```

![grub-install для BIOS](screenshots/18.png)
![grub-mkconfig](screenshots/19.png)

Выхожу из chroot и размонтирую всё:

```bash
exit
umount -R /mnt
```

(Первый раз я опечаталась в `umount` и получила `command not found: unmnt`, пришлось повторить.)

![Выход и umount](screenshots/20.png)

После перезагрузки у меня первым в порядке загрузки стоял оптический диск, поэтому снова поднялся live-образ. Я просто смонтировала массив, зашла в `arch-chroot /mnt` и задала пароль root:

![passwd](screenshots/22.png)

### 3.9. Первая загрузка: Legacy BIOS

Дальше система загрузилась уже с диска. Вот она, моя Arch на RAID1, в режиме BIOS:

![Загрузка в BIOS](screenshots/24.png)

## 4. Переезд на UEFI

1. Выключаю ВМ и включаю галочку **UEFI**.
2. Загружаюсь с live-ISO (теперь уже в UEFI) и снова монтирую систему:

```bash
mount /dev/md0 /mnt
mount /dev/sda2 /mnt/boot
arch-chroot /mnt
```

3. Ставлю GRUB для UEFI на ESP первого диска:

```bash
grub-install --target=x86_64-efi --efi-directory=/boot --bootloader-id=GRUB
```

![grub-install для UEFI](screenshots/26.png)

4. Делаю копию загрузчика на ESP второго диска:

```bash
mkdir /mnt/esp2
mount /dev/sdb2 /mnt/esp2
cp -a /boot/EFI /mnt/esp2/
umount /mnt/esp2
```

![Копия ESP](screenshots/27.png)

5. Создаю **отдельную запись** в NVRAM для второго диска. Именно она позволяет прошивке загрузиться со второго диска, если первый умер:

```bash
efibootmgr --create --disk /dev/sdb --part 2 \
  --label "Arch Linux (sdb)" --loader '\EFI\GRUB\grubx64.efi'
```

Теперь есть `Boot0004 GRUB` (ESP первого диска) и `Boot0005 Arch Linux (sdb)` (ESP второго). У них разные PARTUUID, то есть это действительно два разных раздела.

![efibootmgr --create](screenshots/28.png)

6. **Но тут выяснилось, что одной папки `EFI` мало.** GRUB со второго ESP не находил свои модули (`/boot/grub/x86_64-efi/normal.mod`). Я скопировала на второй ESP вообще всё содержимое `/boot`: модули, `grub.cfg`, ядро и initramfs, и проверила, что `normal.mod` на месте:

```bash
mount /dev/sdb2 /mnt/esp2
cp -a /boot/* /mnt/esp2
ls -l /mnt/esp2/grub/x86_64-efi/normal.mod
umount /mnt/esp2
```

![Полная копия /boot](screenshots/31.png)

## 5. Доказательство, что грузимся через UEFI

`efibootmgr` работает только тогда, когда система загружена через UEFI (в режиме BIOS у неё просто нет доступа к NVRAM), так что сам факт его работы уже говорит за себя. Сначала я сняла вывод в live-окружении, сразу после создания записей:

![efibootmgr -v из live](screenshots/29.png)

А потом, что важнее, из **установленной** системы, загруженной с диска. Обратите внимание на `BootCurrent: 0005`: система стартовала именно через запись `Arch Linux (sdb)`, то есть со вторым ESP всё в порядке. В списке обе записи GRUB с загрузчиком `\EFI\GRUB\grubx64.efi`:

```bash
efibootmgr -v
```

![efibootmgr -v из установленной системы](screenshots/x3.png)

## 6. Настройка GRUB под RAID

Чтобы GRUB уверенно работал с корнем на массиве, в `/etc/default/grub` я поправила две строки:

```
GRUB_DISABLE_LINUX_UUID=true
GRUB_PRELOAD_MODULES="mdraid1x"
```

* первая заставляет передавать ядру `root=/dev/md0` вместо UUID файловой системы;
* вторая подгружает модуль, с которым GRUB читает массив с метаданными 1.x.

После правок конфиг пересоздаётся:

```bash
grub-mkconfig -o /boot/grub/grub.cfg
```

![/etc/default/grub](screenshots/35.png)

> Замечание на будущее: по умолчанию в `GRUB_PRELOAD_MODULES` стояло `"part_gpt part_msdos"`. Я заменила строку целиком, а аккуратнее было бы дописать: `"part_gpt part_msdos mdraid1x"`.

## 7. Главное: ломаю диски и смотрю, что будет

Самая важная часть задания: RAID1, не проверенный на отказ, ничем не лучше одного диска. Поэтому я проверила оба направления: сначала «умирает» первый диск, потом второй.

### 7.1. Отказ первого диска

В настройках ВМ (*Носители → Контроллер SATA*) я убрала `ArchLinux.vdi`, остался только `ArchLinux_1.vdi`:

![Первый диск отключён](screenshots/33.png)

Теперь единственный диск называется `sda`, поэтому моя команда `mount /dev/sdb2 /mnt/esp2` в live-окружении ожидаемо упала с `Can't lookup blockdev`: никакого `sdb` просто нет. А `grub-mkconfig` честно ругнулся, что не нашёл физический том: массив собран из одной половинки.

![grub-mkconfig без второго диска](screenshots/36.png)

Дальше самое главное: система **загрузилась со второго диска** и работает. `cat /proc/mdstat` показывает деградированный массив: `[2/1] [_U]`, жив только один участник.

```bash
cat /proc/mdstat
```

![Массив degraded, диск 1 отключён](screenshots/37.png)

### 7.2. Возвращаю диск, массив собирается обратно

Подключила первый диск обратно, загрузилась и первым делом посмотрела `cat /proc/mdstat`. Оказалось, что mdadm уже сам вернул раздел в массив при старте: `[2/2] [UU]`. Я всё равно попробовала вручную добавить разделы командой `--re-add`, и она ответила `Device or resource busy`. Это нормально: оба раздела уже состоят в массиве, добавлять нечего. А `mdadm --detail /dev/md0` подтверждает: `State : clean`, `Active Devices : 2`, `Failed Devices : 0`, оба участника `active sync`.

```bash
cat /proc/mdstat
mdadm --manage /dev/md0 --re-add /dev/sda3     # busy: раздел уже в массиве
mdadm --manage /dev/md0 --re-add /dev/sdb3     # busy: раздел уже в массиве
mdadm --detail /dev/md0
```

![Массив пересобрался: [UU], clean](screenshots/x1.png)

И `lsblk` для наглядности: на обоих дисках `sdX3` входит в `md0`, а `/boot` смонтирован с `sda2`:

![lsblk и mdstat](screenshots/x2.png)

Если бы после возврата диска массив сам не собрался, то вручную это делается так: `mdadm --manage /dev/md0 --re-add /dev/sdX3` (либо `--add`, если `--re-add` не принимает), а прогресс смотрится в `cat /proc/mdstat`.

### 7.3. Отказ второго диска

Чтобы убедиться, что система переживает отказ **любого** диска, а не только первого, я повторила опыт наоборот: убрала `ArchLinux_1.vdi`, оставив `ArchLinux.vdi`.

![Второй диск отключён](screenshots/x4.png)

Система снова загрузилась, массив снова `degraded` (`[2/1] [U_]`, живой участник `sda3[0]`), всё работает:

![Массив degraded, диск 2 отключён](screenshots/x5.png)

## 8. Грабли, на которые я наступила

* **Забыла, что в chroot нет `sudo`.** Хватило обычного `pacman`, потому что я и так root.
* **Опечатка в `umount`.** `unmnt` не существует, повторила правильно.
* **Первой в порядке загрузки стоял CD.** После «первой» перезагрузки вместо установленной системы поднялся live-образ.
* **Копирования только `/boot/EFI` на второй ESP недостаточно.** GRUB не нашёл `normal.mod`. Скопировать нужно весь `/boot`.
* **После отключения диска имена дисков сдвигаются.** Оставшийся диск становится `sda`, поэтому команды вроде `mount /dev/sdb2` перестают работать, и перед ними стоит смотреть `lsblk`.
* **`--re-add` ответил `busy`.** Не ошибка: раздел уже вернулся в массив автоматически.

## 9. Что бы я доработала

* **Синхронизация ESP.** Ядро и initramfs лежат на ESP, а он не в RAID. После обновления ядра копия на втором диске устареет, и загрузка со второго диска возьмёт старую версию. Выход: обновлять копию, например
  ```bash
  mount /dev/sdb2 /mnt/esp2 && rsync -a --delete /boot/ /mnt/esp2/ && umount /mnt/esp2
  ```
  или повесить это на pacman-хук.
* **`/boot` в `fstab`.** `genfstab -U` записал ESP первого диска по UUID. Если этого диска нет, systemd может ждать его до таймаута. Для `/boot` стоит добавить `nofail` (и, например, `x-systemd.device-timeout=5s`).
* **`GRUB_PRELOAD_MODULES`.** Вернуть туда `part_gpt part_msdos`, см. раздел 6.

## 10. Шпаргалка со всеми командами

```bash
# --- разметка и массив ---
cfdisk /dev/sda ; cfdisk /dev/sdb          # BIOS boot 1M, EFI 1G, RAID остальное
mdadm --create --verbose /dev/md0 --level=1 --raid-devices=2 /dev/sda3 /dev/sdb3
mkfs.fat -F32 /dev/sda2 ; mkfs.fat -F32 /dev/sdb2
mkfs.ext4 /dev/md0

# --- установка ---
mount /dev/md0 /mnt ; mkdir /mnt/boot ; mount /dev/sda2 /mnt/boot
pacstrap /mnt base linux linux-firmware mdadm efibootmgr dosfstools grub
genfstab -U /mnt >> /mnt/etc/fstab
arch-chroot /mnt

# --- в chroot ---
mdadm --detail --scan >> /etc/mdadm.conf
pacman -S nano
# /etc/mkinitcpio.conf: добавить mdadm_udev перед filesystems
mkinitcpio -P
grub-install --target=i386-pc /dev/sda ; grub-install --target=i386-pc /dev/sdb   # BIOS
grub-mkconfig -o /boot/grub/grub.cfg
passwd

# --- после включения UEFI (из live, с монтированием как выше) ---
grub-install --target=x86_64-efi --efi-directory=/boot --bootloader-id=GRUB
mkdir /mnt/esp2 ; mount /dev/sdb2 /mnt/esp2 ; cp -a /boot/* /mnt/esp2 ; umount /mnt/esp2
efibootmgr --create --disk /dev/sdb --part 2 --label "Arch Linux (sdb)" --loader '\EFI\GRUB\grubx64.efi'
efibootmgr -v
# /etc/default/grub: GRUB_DISABLE_LINUX_UUID=true, GRUB_PRELOAD_MODULES="... mdraid1x"
grub-mkconfig -o /boot/grub/grub.cfg

# --- проверка отказа ---
cat /proc/mdstat                                  # [2/1] при одном диске
mdadm --detail /dev/md0
mdadm --manage /dev/md0 --re-add /dev/sdX3        # если диск сам не вернулся в массив
cat /proc/mdstat                                  # [2/2] [UU]
```
