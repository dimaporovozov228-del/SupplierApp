# Установка и запуск

Для запуска нужен компьютер с Windows. Для сборки установите Visual Studio с компонентом «Разработка классических приложений .NET» и пакетом нацеливания .NET Framework 4.8. Проект собирается в режиме x86, поскольку для базы используется 32-разрядный `Microsoft.Jet.OLEDB.4.0`.

1. Установите [Git для Windows](https://git-scm.com/install/windows) и проверьте установку командой `git --version`.
2. Скачайте ветку с материалами практики.

   ```powershell
   git clone --single-branch --branch practice/pm03-git https://github.com/dimaporovozov228-del/SupplierApp.git
   cd SupplierApp
   ```

3. Откройте `SupplierApp.sln` в Visual Studio и выберите конфигурацию `Release | x86`.
4. Соберите решение. Проверьте, что в `SupplierApp/bin/Release` рядом с `SupplierApp.exe` лежат файл `SupplierApp.exe.config` и каталог `Database` с файлом `SupplierApp.mdb`.
5. Запустите программу клавишей F5 или через `SupplierApp.exe`. Данные для учебного входа указаны в [основном README](../../README.md#запуск).

Для автоматических проверок запустите `Tests/Run-SmokeTests.ps1` из корня проекта в PowerShell. Штатный скрипт собирает проект в Release x86, затем запускает тесты на отдельной копии базы. Для ручных опытов с заказами используйте отдельную копию каталога запуска.

Если программа сообщает, что провайдер Jet не зарегистрирован, проверьте, что сборка и запускаемый процесс 32-разрядные. Сведения о структуре базы и варианте с ACE приведены в [DATABASE.md](../../DATABASE.md).
