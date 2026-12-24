<p align="center">
  <img src="icon.png" width="120" alt="DUS">
</p>

<h1 align="center">ABI помощник торговца byDUSSHNILA</h1>

<p align="center">
  <b>Узнаёт предмет у торговца в Arena Breakout: Infinite по звуку</b><br>
  <b>Русский</b> · <a href="#english">English</a> · <a href="#portugues">Português</a> · <a href="#japanese">日本語</a> · <a href="#chinese">中文</a>
</p>

<p align="center">
  <a href="../../releases/latest"><img src="https://img.shields.io/badge/Скачать-последняя%20версия-c828ff?style=for-the-badge" alt="Скачать"></a>
  <a href="https://discord.gg/KFK4RFuync"><img src="https://img.shields.io/badge/Discord-сервер-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord"></a>
  <a href="https://www.twitch.tv/dusshnila"><img src="https://img.shields.io/badge/Twitch-dusshnila-9146FF?style=for-the-badge&logo=twitch&logoColor=white" alt="Twitch"></a>
</p>

<p align="center">
  <img src="screenshot.png" width="760" alt="ABI помощник торговца">
</p>

> [!WARNING]
> **Используйте на свой страх и риск.** Это неофициальный фанатский проект, сделанный в ознакомительных и развлекательных целях. Он никак не связан с разработчиками Arena Breakout: Infinite. Использование стороннего ПО может нарушать правила игры. Автор не несёт ответственности за блокировку аккаунта и любые другие последствия.

## Что это

Программа слушает звук игры и сравнивает звук предмета, который вы перетаскиваете у торговца, со своей библиотекой звуков. Затем показывает ближайшие **красные** предметы с картинками.

- Только слушает звук из колонок или наушников. **Не читает память и файлы игры, ничего не внедряет и ничего не нажимает за вас.**
- Учитывает фоновый шум игры при сравнении.
- Горячая клавиша Старт/Стоп (по умолчанию **F8**), работает и из игры.
- Узнаёт предметы и на фоне сирен, писка и музыки: долгие узкие тоны вырезаются из звука.
- Каждый звук — отдельная карточка: сверху найденный звук (рамка цвета его редкости), ниже похожие и ближайший красный.
- Компактный режим, прозрачность окна, 5 языков интерфейса (RU / EN / PT / JA / ZH).
- Один exe-файл без установки. Нужна Windows 10 или 11 (64-бит). Текущая версия — **4.4**.

## Как пользоваться

1. Подойдите к торговцу, откройте программу и нажмите **«Старт»** (или **F8**). Программа закрепится поверх окон и начнёт слушать звук.
2. Перетаскивайте предметы у торговца. Программа будет сопоставлять их звуки с библиотекой.
3. Когда закончите, нажмите **«Стоп»** (или **F8**). Программа перестанет слушать и свернётся.

По клеткам на фоне картинок видно, сколько места занимает предмет (1×1, 2×1, 3×2…). Если у одного звука несколько предметов, ориентируйтесь по размеру.

> [!NOTE]
> При запуске Windows спросит разрешение на запуск от имени администратора. Нажмите **«Да»**. Игра с античитом работает от администратора, и без этих прав Windows не передаёт программе нажатие F8 из игры.
>
> Если появится синее окно SmartScreen «Windows защитила ваш компьютер», нажмите **«Подробнее» → «Выполнить в любом случае»**. Оно появляется, потому что у программы нет платной цифровой подписи. Подлинность файла проверяется по SHA-256 (ниже).

## Скачать и проверить

Скачивайте программу **только** со страницы [Releases](../../releases/latest).

> [!IMPORTANT]
> **Перед запуском обязательно сверяйте SHA-256.** Если файл изменён хоть на один байт, отпечаток будет другим.

**SHA-256 оригинала:** `5f3d55ec81ff5ebfcadefc05533dd5b0753e24378b36e71cdb5332c17d1ca988`

**Как проверить, что файл оригинальный:**

1. Откройте папку, куда скачали программу.
2. Зажмите **Shift**, нажмите правой кнопкой по пустому месту и выберите **«Открыть в терминале»** (или «Открыть окно PowerShell здесь»).
3. Вставьте команду и нажмите Enter:
   ```powershell
   Get-FileHash .\*.exe
   ```
4. Сравните строку **Hash** с отпечатком выше. Большие или маленькие буквы значения не имеют.

✅ Совпадает: файл оригинальный.
❌ Не совпадает: файл изменён или повреждён. Не запускайте его и скачайте заново со страницы Releases.

## Обратная связь

Идеи, предложения и предметы, которые не распознаются, пишите в [Discord](https://discord.gg/KFK4RFuync).
Поддержать автора: [donationalerts.com/r/dusshnila](https://www.donationalerts.com/r/dusshnila)

## Лицензия

Программа бесплатна для личного использования. Изменять её, распространять изменённые копии и перевыкладывать без разрешения автора нельзя. Подробно — в [LICENSE.txt](LICENSE.txt).

---

<a id="english"></a>

# English

**Recognises items at the merchant in Arena Breakout: Infinite by their sound.**

> [!WARNING]
> **Use at your own risk.** This is an unofficial fan project made for educational and entertainment purposes. It is not affiliated with the developers of Arena Breakout: Infinite. Using third-party software may violate the game's rules. The author is not responsible for account bans or any other consequences.

## What it is

The program listens to the game sound and compares the sound of the item you drag at the merchant against its sound library. It then shows the closest **red** items with pictures.

- It only listens to the sound from your speakers or headphones. **It does not read the game's memory or files, inject anything, or press anything for you.**
- It accounts for the game's background noise when comparing sounds.
- Start/Stop hotkey (**F8** by default), works from inside the game too.
- Recognises items even over sirens, beeping and music: long narrow tones are cut out of the sound.
- Each sound gets its own card: the matched sound on top (framed in its rarity colour), similar sounds and the nearest red one below.
- Compact mode, window transparency, 5 interface languages (RU / EN / PT / JA / ZH). The program starts in Russian: click the rightmost button in the top-right corner (settings, to the right of «?») and choose **EN** in the «Язык» row.
- A single exe, nothing to install. Requires Windows 10 or 11 (64-bit). Current version: **4.4**.

## How to use

1. Go to the merchant, open the program and press **«Start»** (or **F8**). The program stays on top of other windows and starts listening.
2. Drag items at the merchant. The program matches their sounds against the library.
3. When you are done, press **«Stop»** (or **F8**). The program stops listening and minimizes.

The grid in the background of each picture shows how many cells the item takes (1×1, 2×1, 3×2…). If one sound belongs to several items, use the size to tell them apart.

> [!NOTE]
> At launch Windows asks for permission to run as administrator. Click **«Yes»**. The game runs as administrator because of its anti-cheat, and without these rights Windows does not pass the F8 key press from the game to the program.
>
> If a blue SmartScreen window "Windows protected your PC" appears, click **"More info" → "Run anyway"**. It appears because the program has no paid code-signing certificate. Use the SHA-256 below to check the file is genuine.

## Download and verify

Download the program **only** from the [Releases](../../releases/latest) page.

> [!IMPORTANT]
> **Always verify the SHA-256 before running the file.** If the file is changed by even one byte, the fingerprint will be different.

**SHA-256 of the original:** `5f3d55ec81ff5ebfcadefc05533dd5b0753e24378b36e71cdb5332c17d1ca988`

**How to check that the file is original:**

1. Open the folder where you downloaded the program.
2. Hold **Shift**, right-click an empty space and choose **"Open in Terminal"** (or "Open PowerShell window here").
3. Paste this command and press Enter:
   ```powershell
   Get-FileHash .\*.exe
   ```
4. Compare the **Hash** line with the fingerprint above. Upper or lower case doesn't matter.

✅ Matches: the file is original.
❌ Doesn't match: the file was modified or damaged. Don't run it, and download it again from the Releases page.

## Feedback

Send ideas, suggestions and items that are not recognised to [Discord](https://discord.gg/KFK4RFuync).
Support the author: [donationalerts.com/r/dusshnila](https://www.donationalerts.com/r/dusshnila)

## License

The program is free for personal use. Modifying it, distributing modified copies or re-uploading it without the author's permission is not allowed. See [LICENSE.txt](LICENSE.txt) for details.

---

<a id="portugues"></a>

# Português

**Reconhece itens no mercador em Arena Breakout: Infinite pelo som.**

> [!WARNING]
> **Use por sua conta e risco.** Este é um projeto de fã não oficial, feito para fins educativos e de entretenimento. Não tem nenhuma ligação com os desenvolvedores de Arena Breakout: Infinite. Usar software de terceiros pode violar as regras do jogo. O autor não se responsabiliza por banimentos de conta ou quaisquer outras consequências.

## O que é

O programa ouve o som do jogo e compara o som do item que você arrasta no mercador com a sua biblioteca de sons. Depois mostra os itens **vermelhos** mais próximos, com imagens.

- Só ouve o som das caixas de som ou dos fones. **Não lê a memória nem os arquivos do jogo, não injeta nada e não aperta nada por você.**
- Atalho Iniciar/Parar (**F8** por padrão), funciona também dentro do jogo.
- Reconhece itens mesmo com sirenes, bipes e música ao fundo.
- Interface em português. Na primeira abertura o programa está em russo: clique no último botão do canto superior direito (configurações, à direita do «?») e, na linha «Язык», escolha **PT**.
- Um único arquivo exe, sem instalação. Requer Windows 10 ou 11 (64 bits).

## Como usar

1. Vá até o mercador, abra o programa e pressione **«Iniciar»** (ou **F8**). O programa fica por cima das outras janelas e começa a ouvir.
2. Arraste os itens no mercador. O programa compara os sons deles com a biblioteca.
3. Quando terminar, pressione **«Parar»** (ou **F8**). O programa para de ouvir e é minimizado.

> [!NOTE]
> Ao abrir, o Windows pede permissão para executar como administrador: clique em **«Sim»**. Sem isso, o F8 não funciona dentro do jogo.
>
> Se aparecer a janela azul «O Windows protegeu o computador», clique em **«Mais informações» → «Executar assim mesmo»**. Ela aparece porque o programa não tem assinatura digital paga. Confira a autenticidade do arquivo pelo SHA-256 abaixo.

## Baixar e verificar

Baixe o programa **somente** na página [Releases](../../releases/latest).

**SHA-256 do original:** `5f3d55ec81ff5ebfcadefc05533dd5b0753e24378b36e71cdb5332c17d1ca988`

Para verificar: na pasta do programa, segure **Shift**, clique com o botão direito em um espaço vazio, escolha **«Abrir no Terminal»** (ou «Abrir janela do PowerShell aqui») e execute:

```powershell
Get-FileHash .\*.exe
```

✅ A linha **Hash** é igual ao valor acima: o arquivo é original.
❌ É diferente: não execute o arquivo e baixe de novo na página Releases.

## Contato e licença

Ideias, sugestões e itens que não são reconhecidos: [Discord](https://discord.gg/KFK4RFuync).
Gratuito para uso pessoal. É proibido modificar, distribuir cópias modificadas ou republicar sem permissão do autor. Detalhes em [LICENSE.txt](LICENSE.txt).

---

<a id="japanese"></a>

# 日本語

**Arena Breakout: Infinite の商人画面で、アイテムを音で判別します。**

> [!WARNING]
> **自己責任でご利用ください。** これは非公式のファンプロジェクトで、学習と娯楽を目的として作られています。Arena Breakout: Infinite の開発元とは一切関係ありません。サードパーティ製ソフトの使用はゲームの規約に違反する可能性があります。アカウントの停止やその他の結果について、作者は一切責任を負いません。

## 概要

ゲームの音を聞き取り、商人のところでドラッグしたアイテムの音を内蔵の音声ライブラリと照合します。そして最も近い**赤**アイテムを画像付きで表示します。

- スピーカーやヘッドホンの音を聞くだけです。**ゲームのメモリやファイルを読み取らず、何も注入せず、代わりにキーを押すこともありません。**
- 開始/停止のホットキー（標準は **F8**）。ゲーム中でも使えます。
- サイレン、ビープ音、音楽が鳴っていても認識できます。
- 日本語表示に対応。初回起動時はロシア語で表示されます。右上の一番右のボタン（設定、「?」の右）を押し、「Язык」の行で **日本** を選んでください。
- インストール不要の exe ファイル1つ。Windows 10 / 11（64ビット）が必要です。

## 使い方

1. 商人のところへ行き、プログラムを開いて **「開始」**（または **F8**）を押します。ウィンドウが最前面に固定され、音を聞き始めます。
2. 商人のアイテムをドラッグします。その音をライブラリと照合します。
3. 終わったら **「停止」**（または **F8**）を押します。聞き取りをやめてウィンドウが最小化されます。

> [!NOTE]
> 起動時に Windows が管理者として実行する許可を求めます。**「はい」** を押してください。許可しないと、ゲーム中に F8 が効きません。
>
> 青い「Windows によって PC が保護されました」画面が出た場合は、**「詳細情報」→「実行」** を押してください。有料のコード署名がないため表示されます。ファイルが本物かどうかは下の SHA-256 で確認できます。

## ダウンロードと確認

ダウンロードは必ず [Releases](../../releases/latest) ページから行ってください。

**オリジナルの SHA-256：** `5f3d55ec81ff5ebfcadefc05533dd5b0753e24378b36e71cdb5332c17d1ca988`

確認方法：プログラムのフォルダーで **Shift** を押しながら空いている場所を右クリックし、**「ターミナルで開く」**（または「PowerShell ウィンドウをここで開く」）を選んで、次のコマンドを実行します。

```powershell
Get-FileHash .\*.exe
```

✅ **Hash** の値が上と一致すれば、オリジナルのファイルです。
❌ 一致しない場合は実行せず、Releases ページからもう一度ダウンロードしてください。

## 連絡先・ライセンス

アイデア、ご提案、認識されないアイテムは [Discord](https://discord.gg/KFK4RFuync) へ。
個人利用は無料です。作者の許可なく改変、改変版の配布、再アップロードを行うことはできません。詳しくは [LICENSE.txt](LICENSE.txt) をご覧ください。

---

<a id="chinese"></a>

# 中文（简体）

**在《暗区突围：无限》（Arena Breakout: Infinite）中，通过声音识别商人处的物品。**

> [!WARNING]
> **使用风险自负。** 这是一个非官方的粉丝项目，仅供学习和娱乐。它与《暗区突围：无限》的开发者没有任何关系。使用第三方软件可能违反游戏规则。作者不对账号封禁或其他任何后果承担责任。

## 简介

程序监听游戏声音，把你在商人处拖动的物品的声音与内置声音库比对，然后显示最接近的**红色**物品及其图片。

- 只监听音箱或耳机里的声音。**不读取游戏内存或文件，不注入任何东西，也不会替你按键。**
- 开始/停止快捷键（默认 **F8**），在游戏中也能使用。
- 即使有警报声、蜂鸣声或音乐，也能识别物品。
- 支持中文界面。首次启动时界面为俄语：点击右上角最右边的按钮（设置，在「?」右侧），在「Язык」一行选择 **中文**。
- 单个 exe 文件，无需安装。需要 Windows 10 或 11（64 位）。

## 使用方法

1. 走到商人旁边，打开程序并按 **「开始」**（或 **F8**）。程序会置于其他窗口之上并开始监听。
2. 拖动商人处的物品，程序会把它们的声音与声音库比对。
3. 结束后按 **「停止」**（或 **F8**）。程序停止监听并最小化。

> [!NOTE]
> 启动时 Windows 会请求以管理员身份运行，请点击 **「是」**。否则在游戏中 F8 无法生效。
>
> 如果出现蓝色的「Windows 已保护你的电脑」窗口，请点击 **「更多信息」→「仍要运行」**。出现这个窗口是因为程序没有付费的数字签名。可以用下面的 SHA-256 核对文件是否为原版。

## 下载和校验

请**只**从 [Releases](../../releases/latest) 页面下载。

**原版 SHA-256：** `5f3d55ec81ff5ebfcadefc05533dd5b0753e24378b36e71cdb5332c17d1ca988`

校验方法：在程序所在文件夹中按住 **Shift**，右键单击空白处，选择 **「在终端中打开」**（或「在此处打开 PowerShell 窗口」），然后运行：

```powershell
Get-FileHash .\*.exe
```

✅ **Hash** 一行与上面的值一致：文件是原版。
❌ 不一致：请不要运行该文件，并从 Releases 页面重新下载。

## 反馈和许可

想法、建议以及无法识别的物品，请发到 [Discord](https://discord.gg/KFK4RFuync)。
个人使用免费。未经作者许可，禁止修改、传播修改版或重新上传。详见 [LICENSE.txt](LICENSE.txt)。
