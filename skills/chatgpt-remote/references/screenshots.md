# Скриншоты — доказательства, а не иллюстрации

Делай снимки на значимых этапах, исходя из задания и отчётов-образцов. Сохраняй оригинальный PNG в screenshots внутри папки задачи. Не масштабируй, не перекодируй в JPEG/WebP, не дорисовывай интерфейс. Не отправляй снимки в публичные сервисы и не загружай в библиотеку ChatGPT для обычной локальной работы. Навигационные снимки можно анализировать отдельно и не включать в отчёт.

Перед захватом проверь фокус, отсутствие перекрывающих окон, корректную область, видимость нужных параметров и отсутствие посторонних/чувствительных данных. Захват прямоугольника экрана не является захватом скрытого окна. Проверь фактическое разрешение; размер всего дисплея и размер окна различаются. Учитывай несколько мониторов, отрицательные координаты origin и DPI. Настройки существующей проверенной установки: WINDOWS_MCP_DISABLE_FLASH=true, WINDOWS_MCP_SCREENSHOT_SCALE=1.0, WINDOWS_MCP_MAX_IMAGE_SIZE=none. Не меняй их автоматически.

## Нативный захват Windows (без ввода)

Если видимая область задачи уже проверена и доступна без переключения окна, можно захватить её напрямую через System.Drawing.Graphics.CopyFromScreen, без обязательного запуска MCPorter/WindowsMCP. Это чтение пикселей, а не разрешение на ввод; не захватывай лишние области экрана. Координаты должны быть проверены в фактической экранной системе с учётом DPI. Если окно перекрыто, снимок недостоверен. Не активируй окно через неавторизованный ввод ради снимка.

Пример PowerShell (workspace, left, top, width, height определены и проверены заранее):
```powershell
$ErrorActionPreference = 'Stop'
Add-Type -AssemblyName System.Drawing
Add-Type -AssemblyName System.Windows.Forms
$dir = Join-Path $workspace 'screenshots'
New-Item -ItemType Directory -Path $dir -Force | Out-Null
$target = Join-Path $dir '001-model.png'
if (Test-Path -LiteralPath $target) { throw 'Choose a new screenshot name' }
$rect = New-Object System.Drawing.Rectangle($left, $top, $width, $height)
if ($width -le 0 -or $height -le 0 -or ![System.Windows.Forms.SystemInformation]::VirtualScreen.Contains($rect)) { throw 'Invalid capture rectangle' }
# Проверить, что прямоугольник целиком на видимом дисплее и содержит только нужную область.
$bmp = New-Object System.Drawing.Bitmap($width, $height)
$g = [System.Drawing.Graphics]::FromImage($bmp)
try {
    $g.CopyFromScreen($left, $top, 0, 0, $bmp.Size)
    $fs = [IO.File]::Open($target,[IO.FileMode]::CreateNew)
    try { $bmp.Save($fs,[System.Drawing.Imaging.ImageFormat]::Png) } finally { $fs.Dispose() }
} finally { $g.Dispose(); $bmp.Dispose() }
Get-Item -LiteralPath $target | Select-Object FullName,Length
```
Если требуется кадрирование уже сохранённого снимка, создай новый PNG из выбранной прямоугольной области без изменения масштаба и без дорисовки; сохрани исходный PNG. При точном захвате области дополнительная обрезка не нужна.

## Штатный WindowsMCP Screenshot

Проверенный транспорт: Screenshot use_annotation=false --output json возвращает PNG как content image с data Base64. Если версия поддерживает безопасное локальное сохранение оригинала в нужный путь, можно использовать его после проверки схемы. Иначе декодируй ответ локально, не печатай Base64 в чат. Пример PowerShell (переменные $p и $workspace уже проверены; регион при необходимости задаётся по актуальному Snapshot, не копируй координаты прежнего окна):
```powershell
$ErrorActionPreference = 'Stop'
$dir = Join-Path $workspace 'screenshots'
New-Item -ItemType Directory -Path $dir -Force | Out-Null
$target = Join-Path $dir '001-model.png'
if (Test-Path -LiteralPath $target) { throw 'Choose a new screenshot name' }
$raw = npx.cmd --yes mcporter --config $p call windows-mcp.Screenshot use_annotation=false --output json
if ($LASTEXITCODE -ne 0) { throw 'Screenshot call failed' }
$obj = ($raw -join "`n") | ConvertFrom-Json
if ($obj.isError) { throw 'Screenshot returned an error' }
$img = @($obj.content | Where-Object { $_.type -eq 'image' -and $_.mimeType -eq 'image/png' })
if ($img.Count -ne 1 -or !$img[0].data) { throw 'Expected exactly one PNG' }
$bytes = [Convert]::FromBase64String($img[0].data)
if ($bytes.Length -lt 8 -or [BitConverter]::ToString($bytes,0,8) -ne '89-50-4E-47-0D-0A-1A-0A') { throw 'Invalid PNG header' }
$fs = [IO.File]::Open($target,[IO.FileMode]::CreateNew)
try { $fs.Write($bytes,0,$bytes.Length) } finally { $fs.Dispose() }
Get-FileHash -LiteralPath $target -Algorithm SHA256
Get-Item -LiteralPath $target | Select-Object FullName,Length
```
Для crop передавай region=[left,top,right,bottom] только по проверенной схеме и актуальному положению окна. После записи проверь читаемость PNG и размеры средствами изображения, затем визуально проверь нужный кадр через Desktop Commander read_file (image content) или WindowsMCP. При передаче image content показывай изображение, а не всю строку Base64. Убедись, что скриншот отражает фактический этап, а не случайно предыдущий кадр. При неудаче создай новый снимок, отметь какой принят. Для серии храни связь этап ↔ имя ↔ подпись; при необходимости размер и SHA-256.

Ограничение, доказанное испытаниями: изображение в ответе MCP не становится автоматически файлом в облачной рабочей папке ChatGPT; отдельная загрузка изображения может преобразовать формат. Поэтому по умолчанию храни исходники на компьютере, а не пытайся переносить каждый снимок в облако. Не заявляй о создании облачного файла, если его существование не проверено.
