## 
9c42d60965ab6023da2db040106e8510c9de2ef4

toBuild:
[SUN_watching-sun_find_west_v2_exe-build.zip](https://github.com/user-attachments/files/35063177/SUN_watching-sun_find_west_v2_exe-build.zip)


build command
> PowerShellとcmdのビルドコマンドです。プロジェクトのルート(`build_exe.bat` のあるフォルダ)で実行してください。
>
> **PowerShell**
> ```powershell
> # 初回のみ: 仮想環境の作成
> py -3.13 -m venv .venv
> .\.venv\Scripts\Activate.ps1   # 実行ポリシーで止まる場合: Set-ExecutionPolicy -Scope Process Bypass
>
> python -m pip install --upgrade pip
> python -m pip install -e .
> python -m pip install zwoasi pyinstaller
>
> # onedir (既定): dist\sun_find_west_v2\sun_find_west_v2.exe
> $env:ONEFILE = "0"
> pyinstaller --noconfirm --clean sun_find_west_v2.spec
> Copy-Item sun_find_west_v2\config\config.yaml dist\sun_find_west_v2\config.yaml -Force
>
> # 単一exeにする場合 (dist\sun_find_west_v2.exe)
> # $env:ONEFILE = "1"
> # pyinstaller --noconfirm --clean sun_find_west_v2.spec
> # Copy-Item sun_find_west_v2\config\config.yaml dist\config.yaml -Force
> ```
>
> **cmd**
> ```bat
> py -3.13 -m venv .venv
> call .venv\Scripts\activate.bat
>
> python -m pip install --upgrade pip
> python -m pip install -e .
> python -m pip install zwoasi pyinstaller
>
> set ONEFILE=0
> pyinstaller --noconfirm --clean sun_find_west_v2.spec
> copy /y sun_find_west_v2\config\config.yaml dist\sun_find_west_v2\config.yaml
> ```
>
> 単一exeにする場合は `set ONEFILE=1` にして、コピー先を `dist\config.yaml` に変えてください。
>
> `.venv` を作成済みなら、2回目以降は有効化とpyinstallerの行だけで足ります。