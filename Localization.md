These steps cover the converter interface. Keep game content out of translation catalogs.

The main command's help, progress and status messages use a flat UTF-8 JSON catalog. The English text is the key. Keep keys intact and translate values using a text editor or a service such as Crowdin or Weblate configured for flat JSON. Exchange only the catalog. No service credentials, game data or network access are required by the converter.

~~~powershell
python -m tools.localize export D:\work\en.json
# After downloading a translated file from the community project
python -m tools.localize build D:\work\translated.json D:\work\ui.json
if ($LASTEXITCODE) { throw "Catalog validation failed" }
$env:PS2WII_CATALOG = "D:\work\ui.json"
python ps2wii.py inspect --help
~~~

Preserve named fields and formatting such as `{address:#010x}`. Fields can change order. Blank or absent values use English. Invalid fields, repeated keys, outdated keys, control characters and percent expansion fail validation before replacement. A build can run this step again after receiving a new catalog. Each new invocation reads the selected file. Remove the environment variable to use English.

This workflow leaves command syntax, machine-readable reports and game content unchanged. Detailed technical errors, Python's built-in argument labels and separate utilities may still appear in English. There is no mid-command reload or automatic connection to a translation service.
