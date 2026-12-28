```ini
# #######################################################################################
#                                                                                       #
#   Arch Linux Server                                                                   #
#   Device: Asus M60J                                                                   #
#                                                                                       #
# #######################################################################################
```

# Разметка диска

Выбираем подходящий диск и начинаем размечать систему:

```bash
lsblk

cfdisk /dev/ИМЯ_ДИСКА
```

Пример разметки разделов:

- /dev/ИМЯ_РАЗДЕЛА_ДИСКА_1 1 ГБ EFI System.
- /dev/ИМЯ_РАЗДЕЛА_ДИСКА_2 4 ГБ Linux swap.
- /dev/ИМЯ_РАЗДЕЛА_ДИСКА_3 Оставшееся пространство Linux root (x86-64).

```text
Размер swap зависит от объёма ОЗУ и необходимости использования гибернации. На данном устройстве 8 ГБ ОЗУ, следовательно, для `swap` желательно выделить половину — то есть 4 ГБ. `swap` не нужен при объёме ОЗУ выше 8 ГБ.
```

## Форматирование системы

Форматируем диск:

```bash
mkfs.vfat -F 32 /dev/ИМЯ_РАЗДЕЛА_ДИСКА_1

mkfs.ext4 /dev/ИМЯ_РАЗДЕЛА_ДИСКА_3
```

- `mkfs.vfat`: форматирует EFI-раздел в FAT32.
- `mkfs.ext4`: форматирует корневой раздел в ext4.

Инициализируем и включаем Swap:

```bash
mkswap /dev/ИМЯ_РАЗДЕЛА_ДИСКА_2

swapon /dev/ИМЯ_РАЗДЕЛА_ДИСКА_2
```

## Монтирование системы

Создаём директорию для EFI-загрузчика и монтируем его:

```bash
mount /dev/ИМЯ_РАЗДЕЛА_ДИСКА_3 /mnt

mkdir -p /mnt/boot

mount /dev/ИМЯ_РАЗДЕЛА_ДИСКА_1 /mnt/boot
```

---

# Подготовка системы

## Установка пакетов

```bash
pacstrap -K /mnt \
base linux linux-firmware intel-ucode \
base-devel sudo nano git networkmanager \
openssh nftables fail2ban \
reflector curl wget \
htop rsync smartmontools
```

- `base`: минимальный набор для работы системы (pacman, coreutils, findutils, grep, sed).
- `linux`: ядро.
- `linux-firmware`: прошивки для оборудования.
- `intel-ucode`: для исправления ошибок процессора.
- `base-devel`: набор утилит для компиляции и сборки программ из исходного кода.
- `sudo`: выполнение команд с правами администратора из-под обычного пользователя.
- `nano`: терминальный текстовый редактор.
- `git`: система контроля версий для клонирования и обновления репозиториев.
- `networkmanager`: служба для управления сетевыми подключениями.
- `openssh`: SSH-сервер и клиент для удалённого подключения и передачи файлов.
- `nftables`: современный встроенный файрвол Linux для фильтрации сетевого трафика.
- `fail2ban`: защита от перебора паролей путём временной блокировки IP-адресов.
- `curl`: для передачи данных по HTTP, HTTPS, FTP и другим протоколам.
- `wget`: для скачивания файлов по сети.
- `htop`: интерактивный монитор процессов и ресурсов системы.
- `rsync`: утилита для быстрого копирования и синхронизации файлов и каталогов.
- `smartmontools`: утилиты для проверки состояния и диагностики HDD и SSD.
- `reflector`: автоматически подбирает и обновляет список самых быстрых зеркал Arch Linux.

## Прочие настройки

Генерируем таблицу монтирования файловых систем:

```bash
genfstab -U /mnt >> /mnt/etc/fstab
```

Переходим с флешки внутрь системы:

```bash
arch-chroot /mnt
```

Включаем сетевые службы:

```bash
systemctl enable NetworkManager

systemctl enable sshd

systemctl enable nftables

systemctl enable fail2ban
```

Создаём конфигурацию для хука:

```bash
nano /etc/mkinitcpio.conf
```

Изменяем строки HOOKS и MODULES:

```ini
HOOKS=(base udev autodetect microcode modconf kms keyboard keymap consolefont block filesystems fsck)
MODULES=()
```

Применяем настройки:

```bash
mkinitcpio -P
```

Настраиваем часовой пояс:

```bash
ln -sf /usr/share/zoneinfo/Europe/Moscow/etc/localtime

hwclock --systohc
```

Даём имя компьютеру:

```bash
echo "arch-server" > /etc/hostname
```

Задаём пароль для root:

```bash
passwd
```

Добавляем кастомную команду для обновления зеркал и системы:

```bash
nano ~/.bashrc
```

```ini
fix-mirrors() {
    sudo reflector \
        --latest 20 \
        --country Russia,Germany,Netherlands \
        --age 12 \
        --protocol https \
        --sort rate \
        --save /etc/pacman.d/mirrorlist
}

null() {
    echo ":: Обновление ключей Arch Linux..."
    sudo pacman -Sy --needed --noconfirm archlinux-keyring || return

    echo ":: Запуск обновления системы..."
    yay -Syu --devel || {
        fix-mirrors
        echo ":: Повторная попытка обновления..."
        yay -Syu --devel || return
    }

    echo ":: Очистка кэша пакетов..."
    sudo paccache -r -k 2

    echo ":: Удаление ненужных AUR-зависимостей..."
    yay -Yc || true
    
    echo ":: Сохранение списка установленных пакетов..."
    pacman -Qqen | sort > ~/.pkg_native.txt
    pacman -Qqem | sort > ~/.pkg_aur.txt

    echo ":: Готово."
}
```

## Настройка языка

Настраиваем отображение языков в системе:

```bash
nano /etc/locale.gen
```

Расскоментировать:

```ini
en_US.UTF-8 UTF-8
ru_RU.UTF-8 UTF-8
```

```bash
locale-gen

echo "LANG=en_US.UTF-8" > /etc/locale.conf
```

- `locale-gen`: генерируем выбранные локали.
- `echo "LANG=en_US.UTF-8" > /etc/locale.conf`: устанавливает локаль системы по умолчанию.

## Работа с загрузчиком

Устанавливаем загрузчик GRUB:

```bash
pacman -S grub efibootmgr

grub-install \
    --target=x86_64-efi \
    --efi-directory=/boot \
    --bootloader-id=GRUB

grub-mkconfig -o /boot/grub/grub.cfg
```

---

# Перезапуск

```bash
exit
umount -R /mnt
swapoff -a
reboot
```

- в промежутке перезапуска - вытаскиваем загрузочный диск.

Авторизуемся под root и создаём пользователя:

```bash
useradd -m -G wheel -s /bin/bash имя

passwd имя
```

Разрешаем пользователю использовать sudo:

```bash
EDITOR=nano visudo
```

Расскоментировать строку:

```ini
%wheel ALL=(ALL:ALL) ALL
```

Выходим с root и заходим с созданного пользователя.

Подключаемся к Wi-Fi если нет возможности подключиться по кабелю:

```bash
nmtui
```

---