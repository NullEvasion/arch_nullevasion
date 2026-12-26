```ini
# #######################################################################################
#                                                                                       #
#   Android phone                                                                       #
#   Device: CUBOT KINGKONG MINI 4                                                       #
#                                                                                       #
# #######################################################################################
```

# Установка пакетов

Устанавливаем пакеты от [FossifyOrg](https://github.com/orgs/FossifyOrg):
- `Calculator Gallery File-Manager Calendar Clock Documents Phone Keyboard Camera Contacts Messages`.

Также можно скачать прочие пакеты для удобства:

- [Binary Eye](https://github.com/markusfisch/BinaryEye): скан QR-кодов и штрихкодов.
- [Aegis](https://github.com/beemdevelopment/Aegis): менеджер двухфакторной аутентификации с локальным зашифрованным хранилищем секретов.
- [Markor](https://github.com/gsantner/markor): удобный блокнот.
- [Catima](https://github.com/CatimaLoyalty): кошелёк для карт.

# Сбор информации

Подключаем телефон и проверяем его видимость в системе:

```bash
adb devices -l
```

Создаём папку для сбора информации:

```bash
mkdir -p ~/android-audit
```

Информация об устройстве:

```bash
adb shell getprop ro.product.model > ~/android-audit/device.txt
adb shell getprop ro.build.version.release >> ~/android-audit/device.txt
```

Все установленные пакеты и системные компоненты:

```bash
adb shell pm list packages -f -i \
  | tr -d '\r' | sort \
  > ~/android-audit/packages-all.txt
```

Пакеты, установленные пользователем:

```bash
adb shell pm list packages -3 -f -i \
  | tr -d '\r' | sort \
  > ~/android-audit/packages-user.txt
```

Системные пакеты:
```bash
adb shell pm list packages -s -f -i \
  | tr -d '\r' | sort \
  > ~/android-audit/packages-system.txt
```

Отключённые пакеты:

```bash
adb shell pm list packages -d -f -i \
  | tr -d '\r' | sort \
  > ~/android-audit/packages-disabled.txt
```

# Переназначение ролей

Назначаем звонилку, SMS и клавиатуру непосредственно через `Android Role Manager`:

```bash
adb shell cmd role add-role-holder --user 0 android.app.role.DIALER org.fossify.phone

adb shell cmd role add-role-holder --user 0 android.app.role.SMS org.fossify.messages

adb shell ime set org.fossify.keyboard/.services.SimpleKeyboardIME
```

# Чистка

Удаляем ненужные пакеты:

```bash
installed="$(adb shell pm list packages --user 0 | tr -d '\r')"

for p in \
  com.google.android.apps.nbu.files \
  com.google.android.calendar \
  com.google.android.keep \
  com.google.android.gm \
  com.google.android.dialer \
  com.google.android.apps.maps \
  com.google.android.apps.docs \
  com.google.android.apps.photos \
  com.google.android.apps.bard \
  com.google.android.apps.messaging \
  com.google.android.contacts \
  com.google.android.play.games \
  com.google.android.apps.tachyon \
  com.google.android.calculator \
  com.google.android.videos \
  com.google.android.printservice.recommendation \
  com.google.android.apps.wellbeing \
  com.google.android.projection.gearhead \
  com.google.android.googlequicksearchbox \
  com.google.android.gms.location.history \
  com.google.android.apps.adm \
  com.google.android.feedback \
  com.google.android.apps.restore \
  com.google.android.healthconnect.controller \
  com.google.android.health.connect.backuprestore \
  com.google.android.contactkeys \
  com.google.android.gms.supervision \
  com.google.android.gmsintegration \
  com.google.android.inputmethod.latin \
  com.google.android.deskclock \
  com.google.android.apps.authenticator2 \
  com.google.android.tts \
  com.google.android.apps.setupwizard.searchselector \
  com.android.vending \
  com.google.android.marvin.talkback \
  com.google.android.accessibility.switchaccess \
  com.google.android.verifier \
  com.google.android.apps.safetyhub \
  com.android.user.manual \
  com.android.camera2 \
  com.google.android.onetimeinitializer \
  com.android.soundrecorder
do
  if printf '%s\n' "$installed" | grep -Fxq "package:$p"; then
    echo "Удаляю: $p"
    adb shell pm uninstall --user 0 "$p"
  else
    echo "Уже отсутствует: $p"
  fi
done
```

Отключаем ненужное:

```bash
for p in \
  com.google.android.adservices.api \
  com.google.mainline.adservices \
  com.google.android.ondevicepersonalization.services \
  com.google.android.federatedcompute \
  com.google.android.partnersetup \
  com.google.android.odad \
  com.google.android.as \
  com.google.android.as.oss
do
  adb shell pm disable-user --user 0 "$p"
done
```