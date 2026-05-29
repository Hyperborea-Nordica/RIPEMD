Быстрый старт
=============

Сборка (Windows, GCC)
1) Откройте PowerShell в каталоге проекта, например `C:\Users\dskvortsov\Documents\proj\sch_hashes\RIPEMD`
2) Выполните:
```powershell
gcc -O2 -std=c89 -o ripemd.exe RIPE-MD.C
```

Основные команды
- Хеш файла:
```powershell
./ripemd.exe file.bin
```

- Хеш из stdin (только дайджест):
```powershell
"abc" | ./ripemd.exe
# или
"abc" | ./ripemd.exe -
```

- Строковый литерал (без перевода строки):
```powershell
./ripemd.exe -sabc
```

Самотесты
- Тест скорости:
```powershell
./ripemd.exe -t
```
- ASCII-набор (и пример с бинарными данными):
```powershell
./ripemd.exe -a
```
- Hex-набор (нужны файлы `test*.hex`):
```powershell
./ripemd.exe -x
```

Справка
```powershell
./ripemd.exe -h
```

Подробнее: [README.md](README.md). English: [QUICKSTART_en.md](QUICKSTART_en.md).
