name: build
on: [push, workflow_dispatch]

jobs:
  win:
    runs-on: windows-latest
    steps:
      - uses: actions/checkout@v4

      - name: Диагностика — что вообще лежит в репозитории
        shell: pwsh
        run: |
          Write-Host "=== корень репозитория ==="
          Get-ChildItem -Force | Format-Table Mode, Length, Name -AutoSize
          Write-Host "=== все .py файлы ==="
          $py = Get-ChildItem -Recurse -File -Filter *.py -ErrorAction SilentlyContinue
          if ($py) { $py | ForEach-Object { Write-Host $_.FullName } }
          else { Write-Host "НЕ НАЙДЕНО НИ ОДНОГО .py ФАЙЛА" }

      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Установка PyInstaller
        run: python -m pip install --upgrade pyinstaller

      - name: Сборка
        shell: pwsh
        run: |
          $script = Get-ChildItem -Recurse -File -Filter build.py -ErrorAction SilentlyContinue |
                    Select-Object -First 1
          if (-not $script) {
            throw "build.py не найден нигде в репозитории. Загрузите файлы из чата."
          }
          Write-Host "Использую: $($script.FullName)"
          $dir = $script.DirectoryName
          $gb = Get-ChildItem -Path $dir -Filter gameboost.py -ErrorAction SilentlyContinue
          if (-not $gb) { throw "gameboost.py не лежит рядом с build.py" }
          Set-Location $dir
          python build.py
          if ($LASTEXITCODE -ne 0) { throw "build.py завершился с кодом $LASTEXITCODE" }

      - name: Что получилось
        shell: pwsh
        run: |
          if (Test-Path dist) {
            Get-ChildItem -Recurse dist | Select-Object FullName, Length | Format-Table -AutoSize
          } else { Write-Host "папки dist нет" }

      - uses: actions/upload-artifact@v4
        with:
          name: GameBoost
          path: |
            **/dist/GameBoost/
            **/dist/*.exe
          if-no-files-found: error
          retention-days: 30
