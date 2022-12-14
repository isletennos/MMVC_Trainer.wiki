# 前提条件

- Windows11上で実行
- CUDAのドライバが導入済み
- PythonはWindows標準(3.9)が導入済み
- PowerShell上で設定

# おおまかな流れ

- pipenvとpyinstallerをインストール
- クライアントのソースを配置
- PyInstaller用のpipenv環境の構築
- PyInstallerによるexe生成

# pipenvとpyinstallerをインストール

pipenvのインストールと環境変数の設定をします。

```powershell
pip install --upgrade pip
pip install pipenv
$pythonUserPath = python -m site --user-site
$pythonUserPath = $pythonUserPath.Replace('site-packages', 'Scripts')
$ENV:Path += ";" + $pythonUserPath
$userPath = [System.Environment]::GetEnvironmentVariable("Path", "User")
$userPath += ";" + $pythonUserPath
[System.Environment]::SetEnvironmentVariable("Path", $userPath, "User")
$ENV:PIPENV_VENV_IN_PROJECT = '.venv'
[System.Environment]::SetEnvironmentVariable("PIPENV_VENV_IN_PROJECT", ".venv", "User")
```

pyinstallerをインストールします。

```powershell
pip install pyinstaller
```

# クライアントのソースを配置

適当なフォルダ上で

```powershell
git clone --depth 1 https://github.com/isletennos/MMVC_Client.git
```

などでクライアントのソースをcloneします。

gitが入っていない場合など、zipファイルをダウンロードして展開しても良いです。

以降、クライアントのソースが「MMVC_Client」フォルダ内に入っていることとします。

# PyInstaller用のpipenv環境の構築

「MMVC_Client」フォルダ内にてpipenv環境にて必要なパッケージをインストールします。

```powershell
cd MMVC_Client\python
pipenv install
```

## PyAudioのインストール

PyAudioは素直に入らないのでローカルにファイルをダウンロードして手で入れます。

[Archived: Python Extension Packages for Windows \- Christoph Gohlke](https://www.lfd.uci.edu/~gohlke/pythonlibs/#pyaudio)

から、Pythonのバージョン(3.9)に合わせて「PyAudio‑0.2.11‑cp39‑cp39‑win_amd64.whl」をダウンロードします。

```powershell
pipenv run pip install .\PyAudio-0.2.11-cp39-cp39-win_amd64.whl
```

# PyInstallerでexeファイルの生成

オプション指定が複雑なためバッチファイル化してあるので、下記バッチファイルからPyInstallerを起動してexeを生成します。

```powershell
makeexe.bat
```

「dist」フォルダに「mmvc_client」が生成されます。

# 参考

noisereduce（というかlibrosa）で問題があり、pipenv環境でないと上手く構築できなかったため、pipenv環境の構築が必要  
librosaのregistry.txtが存在しないというエラーは下記エントリを参考に「--collect-data librosa」を付けることで解決  

mac10.15,pyinstaller ,how to deal ...registry.txt · Issue 1289 · librosa/librosa https://github.com/librosa/librosa/issues/1289

「--collect-data librosa」付けなかった場合には、import noisereduce で下記エラーが発生する
pipenvで作った場合、エラーメッセージよりlibrosaのregistry.txtが読み込めないのが問題であるのがわかった
```
 FileNotFoundError: [Errno 2] No such file or directory: 'C:\\Users\\ksato\\AppData\\Local\\Temp\\_MEI133602\\librosa\\util\\example_data\\registry.txt'
```