# Добавление зеркала для push

1. `git remote -v`
2. `git remote remove origin`
3. `git remote add origin <основной URL>`
4. `git remote set-url --add --push origin <URL зеркала>`
5. `git remote set-url --add --push origin <основной URL>`
6. `git push --set-upstream origin main`

## Источники

[^1]: [[Git]]
