# Проверка учебных веток

Выполняйте команды в клоне из [инструкции по запуску](SETUP.md). Ветка `practice/pm03-git` содержит материалы практики. В ветке `practice/pm03-git-checks` сделаны отдельные коммиты с тест-кейсами, результатами и этой памяткой.

```powershell
git status --short --branch
git log --graph --oneline --decorate 37b1be0..HEAD
git diff --name-status 37b1be0..HEAD
git rev-list --parents -n 1 HEAD
git check-ignore -v docs/practice-pm03/notes.local
```

После свежего клонирования в выводе `git status` остаётся одна строка с именем ветки. В графе над `37b1be0` видны пять коммитов с материалами и объединяющий коммит. Два родительских хеша у последнего коммита подтверждают, что в историю вошла отдельная ветка. Все новые файлы находятся в `docs/practice-pm03`.

Чтобы увидеть только содержимое добавленного протокола, используйте `git log --oneline -- docs/practice-pm03/TEST-RESULTS.md`, затем откройте нужную версию через `git show ХЕШ:docs/practice-pm03/TEST-RESULTS.md`.
