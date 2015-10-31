# Разворачивание новой вебни рядом со старой

Новой вебне понадобится отдельный venv:

```sh
virtualenv venv2
```

А также другая ветка ядра:

```sh
git clone git@github.com:artss/point-core core2
cd core2
git checkout www-new
cd ..
```

Устанавливаем зависимости:

```sh
./venv2/bin/pip install -r ./core2/requirements.pip
```

Вытягиваем вебню из гита:

```sh
git clone git@github.com:artss/point-www-new
```

Прописываем ей в settings_local.py пути к ядру и логу:

```python
libs = ['/home/point/core2/lib']

logfile '/home/point/log/www-new.log'
```

Добавляем конфиг upstart:

```sh
cp ./www-new/etc/init/point-www-new.conf /etc/init
```

Принуждаем upstart к подхватыванию конфига:

```sh
initctl reload-configuration
```

Запускаем:

```sh
start point-www-new
```