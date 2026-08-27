# ශෛලීය මාර්ගෝපදේශය

මෙම පිටුවේ `tldr` පිටු සඳහා නිශ්චිත ආකෘතිකරණ උපදෙස් සඳහන් කර ඇත.

## අන්තර්ගතය

1. [සාමාන්‍ය සැකැස්ම](#සාමාන්‍ය-සැකැස්ම)
2. [පිටු](#පිටු)
3. [සාමාන්‍ය ලිවීම්](#සාමාන්‍ය-ලිවීම්)
4. [ශීර්ෂය](#ශීර්ෂය)
5. [උදාහරණ විස්තර](#උදාහරණ-විස්තර)
6. [උදාහරණ විධාන](#උදාහරණ-විධාන)
7. [භාෂා හා පරිවර්තන නීති](#භාෂා-හා-පරිවර්තන-නීති)

## සාමාන්‍ය සැකැස්ම

එක් එක් පිටුවේ මුල් ආකෘතිය පහත දැක්වෙන ආකෘති සැකිල්ල සමග ගැලපිය යුතු අතර, ප්‍රධාන විධාන උදාහරණ 8 ක් උපරිම භාවිතා කරන්න:

```md
# විධානයේ නම

> කෙටි, ඉක්මන් විධාන ලේඛනය.
> එක් පේලියකින් දැක්වීම වඩාත් සුදුසුයි; අත්‍යවශ්‍ය නම් පේලි දෙකකින් දැක්විය හැකියි.
> වැඩිදුර විස්තර: <https://example.com/command_name/help/page>.

- කේත විස්තරය:

`command_name options`

- කේත විස්තරය:

`command_name options`

...
```

උදාහරණ:

```md
# krita

> ඩිජිටල් කලාකරුවන් සඳහා සිතුවම් ඇඳීම හා පින්තාරු කිරීමට නිර්මාණය කරන ලද යෙදුමකි.
> තවද බලන්න: `gimp`.
> වැඩිදුර විස්තර: <https://docs.krita.org/en/reference_manual/linux_command_line.html>.

- Krita ආරම්භ කිරීම:

`krita`

- නිශ්චිත ගොනුවක් විවෘත කරන්න:

`krita {{path/to/image1 path/to/image2 ...}}`

- මුල් ස්ප්ලෑශ් තිරය (splash screen) රහිතව ආරම්භ කරන්න:

`krita --nosplash`

- නිශ්චිත වැඩ තලයක workspace ආරම්භ කරන්න:

`krita --workspace {{Animation}}`

- සම්පූර්ණ තිරය පුරා විවෘත කරන්න:

`krita --fullscreen`
```

> [!NOTE]\
> මෙම පිටුවේ ගොනු නාමය සහ මාතෘකාව එකිනෙකට ගැලපිය යුතුයි. පිටු මාතෘකා uppercase හෝ lowercase අකුරු භාවිත කල හැකි අතර, Markdown පිටු වල ගොනු නාම lowercase අකුරු වලින් පමනක් ලිවිය යුතුය.

ඉහත ආකෘතිය බලාත්මක කරන ලින්ටරයක් (linter) පවතී.
එය ස්වයංක්‍රීයව සෑම pull request සඳහා ක්‍රියාත්මක වේ,
නමුත් ඔබ විසින් එය ස්ථාපනය කර locally පරීක්ෂා කර contribute කරන්න.

```sh
npm install --global tldr-lint
tldr-lint ගොනුව/වෙත/tldr_page.md
```

සම්පූර්ණ බහාලුමක් (directory) සඳහා linter යක් ක්‍රියාත්මක කිරීම වැනි, අනෙකුත් ආකාරයේ `tldr-lint` භාවිත සඳහා මෙම සබැඳිය බලන්න,
[`tldr page on tldr-lint`](https://github.com/tldr-pages/tldr/blob/main/pages/common/tldr-lint.md). විකල්පයක් ලෙස `tldrl` අන්වර්ථ විධානයද භාවිතා කල හැක.

ඔබ භාවිත කරන client යෙදුම මත, ඇතැම් විට `--render` භාවිතයෙන් locally පෙරදසුනක් දැකිය හැක.

```sh
tldr --render ගොනුව/වෙත/tldr_page.md
```

## පිටු

### Platform අතර වෙනස්කම්

මෙහෙයුම් පද්ධති අතර, විධාන වල වෙනස්කම් ඇත යයි ඔබට හැඟේ නම්, (උදා:- Windows හෝ macOS) 
බොහෝ [tldr pages clients](https://github.com/tldr-pages/tldr/wiki/Clients) විසින් වඩාත්ම සුදුසු හා ගැලපෙන අනුවාදය, අවසන් පරිශීලකයා වෙත පෙන්වනු ඇත.

මෙවැනි අවස්ථාවක, Windows අනුවාදයේ `cd ` විධානයේ තොරතුරු (`pages/windows/cd.md` හි ගබඩා කොට ඇති) Windows පරිශීලකයන් වෙත සාමාන්‍යයෙන් පෙන්වනු ලබයි. Linux, macOS හෝ වෙනත් පද්ධති පරිශීලකයන් සඳහා generic/common හි ඇති තොරතුරු පෙන්වනු ලබයි.

හැකි සෑම විටම ගොනු නාමය හා විධාන නාමය ගැලපීමට උත්සාහ කරන්න. ව්‍යාපෘති නාමය භාවිතයෙන් වැලකීමට උපරිම උත්සාහ කරන්න. මෙහි බලාපොරොත්තුව වන්නේ, පරිශීලකයාට උපරිම විනිවිද භාවයෙන් යුතුව පහසුවෙන් විධානය භාවිතා කල හැකි වන ලෙසට සැකසීමයි.

### අන්වර්ථ නාම (aliases)

විධානයක්, අන්වර්ථ නාම වලින් භාවිත කල හැකි නම් (`vim` යන්න `vi` ලෙස භාවිතය), අන්වර්ථ නාම පිටු, මුල් විධානය ඇති පිටු වෙතට පරිශීලකයාව යොමු කල හැකිය.

```md
# විධානයේ_නම

> මෙම විධානය  `original-command-name` සඳහා අන්වර්ථ නාමයක් වේ.

- මුල් විධානය සඳහා ලේඛනය බලන්න:

`tldr original_command_name`
```

උදාහරණ:

```md
# vi

> මෙම විධානය `vim` සඳහා අන්වර්ථ නාමයක් වේ.

- මුල් විධානය සඳහා ලේඛනය බලන්න:

`tldr vim`

```

- පෙර පරිවර්තිත අන්වර්ථ නාම සහිත සැකිලි (templates) [මෙහි](https://github.com/tldr-pages/tldr/blob/main/contributing-guides/translation-templates/alias-pages.md) සොයාගත හැකිය.

### ව්‍යාකූලතාහරණය (Disambiguations)

එකම platform එකෙහි, නම් අතර ගැටීමක් පවතී නම්, ව්‍යාකූලතාවයන් මග හැරීමේ පිටු (Disambiguation Pages) භාවිතයෙන් පරිශීලකයන් වෙනත් පිටු වෙත හරවා යැවීම සිදු කල හැක. එම ගැටීම් පවතින පිටු සඳහා තිතක් තැබීමෙන් පසුව, ගැලපෙන වචනයක් පිටුපසින් යෙදිය යුතුය. පිටුපසින් යෙදීමට වචනයක් නොමැත්තේ නම්, අංක 1 යෙදිය හැක. එම ගැටීම් පවතින නම කෙටි යෙදුමක් (Acronym) නම්, එහි දීර්ඝ නාමය වෙත පරිශීලකයා යොමු කරන්න.

පහත දැක්වෙන අන්දමේ `just.md` පිටුව ව්‍යාකූලතාවය මග හැරීම සඳහා ද  `just.1.md` සහ `just.js.md` පිටු සත්‍ය වශයෙන්ම විධාන දැක්වීම සඳහාද භාවිත කෙරේ.

```md
# just

> `just` යන්න, එවැනි සමාන නම් ඇති විධාන කිහිපයක් හැඳින්වීමට භාවිතා කෙරේ.

- command runner හි ලේඛනය බැලීමට:

`tldr just.1`

- V8 JavaScript runtime හි ලේඛනය බැලීමට:

`tldr just.js`
```

### විධාන කාණ්ඩ කිරීම

ඇතැම් විධාන අනෙකුත් විධාන සමග එකතුව භාවිත කිරීමටම සකසා ඇත. එවිට ඒවා එකම පිටුවකට යෙදීම ඥාණාන්විත වේ.

උදාහරණයක් වශයෙන් `adb disconnect` එක් ආකාරයකින්  භාවිතයට සකසා ඇතත්, `adb` යන්න තනි පිටුවකින් දැක්විය නොහැකි තරම් විශාල එකකි. සාමාන්‍යයෙන් `adb disconnect` යන්න `adb pair` සහ `adb connect` යන විධාන සමග සංයෝජනයකින් යුතුව භාවිත වන බැවින්, එවිට එම විධාන කණ්ඩායම් කොට එකම පිටුවකට යෙදීම සුදුසු වේ. උදාහරණ වශයෙන්:

```md
# adb disconnect

> මෙම විධානය සඳහා උදාහරණ `adb connect` සමග දක්වා ඇත.

- `adb disconnect` සඳහා ලේඛනය බලන්න:

`tldr adb connect`
```

## සාමාන්‍ය ලිවීම්

### අවධාරණය කිරීම්

*italics*, **boldface** හෝ වෙනත් හැඩගැන්වීම් ආකාර යෙදීමෙන් වලකින්න. මේවා client වල අවධාරණය කිරීම් සඳහා ස්ථාපක වශයෙන් භාවිතා කෙරේ.

### Imperative Mood

- **All descriptions must be phrased in the imperative mood.**
- This also applies to all translations by default unless otherwise specified in the language-specific section below.

When writing descriptions for command examples, **check for any grammatical errors**. `Go to the specified directory` is preferred instead of:

- `Going to the specified directory` (should not be in present participle form)
- `This command will go to the specified directory` (it is clear that this example works for *this* comment)
- `Let's go to the specified directory!`
- `Directory change` (use the active form instead of passive, if possible)

උදාහරණ වශයෙන් `සියලුම ගොනු පෙළ දැක්වීම` වෙනුවට, පහත දැක්වෙන ලෙස යොදන්න:

```md
- සියලුම ගොනු පෙළ දක්වන්න:

 `ls`
```

### අනුක්‍රමික කොමාව

- අයිතම 3 ක් හෝ ඊට වැඩි ගණනක් ප්‍රකාශ කරන විට,
ඔක්ස්ෆර්ඩ් කොමාව ලෙසද හැඳින්වෙන,
[අනුක්‍රමික කොමාව](https://en.wikipedia.org/wiki/Serial_comma),
යොදන්න. එසේ නොයෙදීම ව්‍යාකූලතාවයන්ට හේතු කාරක වේ.

> Git branches, tags සහ remotes මකා දමන්න.

ඉහත උදාහරණය අනුක්‍රමික කොමාවක් භාවිත නොකරන බැවින්, පහත දැක්වෙන අවස්ථා දෙකෙන් එකක් විය හැකිය.

- `tags` හා `remotes` යන නමින් ඇති Git branches දෙක මකා දමන්න.
- පහත දැක්වෙන සියල්ල මකා දමන්න: Git branches, Git tags, සහ Git remotes.

මෙම තත්වය විසඳා ගැනීමට අවසන් අයිතමයට පෙර යොදන "සහ" හෝ "හෝ" යන ඒවාට පෙර කොමාවක් යොදන්න.

> Git branches, tags, සහ remotes මකා දමන්න.

> [!NOTE]\
> සන්නාම නාමයන් හෝ ව්‍යාපෘති නාමයන් විස්තර කිරීමේදී, මුලකුර කැපිටල් අකුරක් ලෙසින් දැක්විය හැක. (උදා:- `'git' repository සමගින් වැඩ කළ හැකි මෙවලමකි.` වෙනුවට, `Git repository සමගින් වැඩ කළ හැකි මෙවලමකි.` යන්න භාවිතා කරන්න.).

### විශේෂ අවස්ථා

විධානයක ක්‍රියාකාරීත්වය නැවත පිළිසකර නොහැකි මට්ටමේ හානියක්, ගොනු සැකසුම් පෙළ (filesystem) ට හෝ උපාංගයට සිදු කරයි නම්, සියලුම උදාහරණ වැඩිදුර නොසිතා එයින්ම පිටපත් කොට නැවත අලවා ධාවනය කළ නොහැකි ලෙසින් තැබිය යුතුය.
උදාහරනයක් වශයෙන් `ddrescue --force --no-scrape /dev/sda /dev/sdb` වෙනුවට, `ddrescue --force --no-scrape {{/dev/sdX}} {{/dev/sdY}}` ලෙසින් ලියන්න.  `/dev/sda1` වෙනුවට `{{/dev/sdXY}}`  ස්ථාපකය *දත්ත ගබඩා කිරීමේ අතුරුමුහුණත් (block devices)* සඳහා, භාවිතා කරන්න.

සාමාන්‍යයෙන්, ස්ථාපක (placeholders) දැක්වීමේදී, විධානය සඳහා අවශ්‍ය අගයන් පුරවා ධාවනය කිරීමට වඩාත් පැහැදිලි වන පරිදි දැක්විය යුතුය.

 කෙටි යෙදුම් දීර්ඝ කොට දැක්වීමේදී,(උදා: protocols, tools, හා තවත්) ඒවා සඳහා අදාල භාෂා වල එම තේරුම ගෙන දෙන පරිවර්තන වචන ඇත්නම් පමණක් පරිවර්තනය කරන්න.

විස්තර කරන පේලි වල තාක්ෂණික වචන සඳහා `backticks` භාවිත කරන්න.
පහත ආකාරයේ දෑ සඳහා backticks භාවිත කරන්න:

- මාර්ග (Paths), උදා. `package.json`, `/etc/package.json`.
- යෙදවුම් දිගු (Extensions), උදා. `.dll`.
- විධාන (Commands), උදා. `ls`.
- ප්‍රධාන ආදාන හා ප්‍රතිදාන (Standard streams): `stdout`, `stdin`, `stderr`. සම්පූර්ණ නම් භාවිතා **නොකරන්න** (උදා. standard output).
- හැකුළුම් ඇල්ගොරිතම (Compression algorithms), උදා. `zip`, `7z`, `xz`.

When describing keycaps or a keyboard shortcut for a utility, use the same [keypress syntax](#keypress-syntax) as in example commands. Make sure to enclose it in backticks so that it is not invisible in markdown renderers (i.e. ``Print the last lines of a given file and keep reading it until `<Ctrl c>`:``).

විධානයක් ක්‍රියාකරවීමේදී එයට root privileges අවශ්‍ය නම්, එම යෙදවුම මගින් මුරපදයක් (password) ඇසීමක් සිදු නොකරන විට, එම විධානයට පෙර `sudo` යන්න සමග යොදන්න. (උදා. `sudo apt update`)

ඕනෑම විධානයකට භාවිත වන සාමාන්‍ය UNIX සංකල්පයන්, විස්තර කිරීමෙන් වලකින්න.(i.e. relative/absolute paths, glob patterns/wildcards, special character escaping, program return values, ...)

UNIX පද්ධති වල environment variables දක්වන විට, එම variable එකට පෙර $ සංකේතය භාවිත කර, backticks භාවිතයෙන් එය ආවරණය කරන්න.  (`$VARIABLE_NAME`). 
උදාහරණ වශයෙන්: "`$JAVA_HOME` environment variable එක කළමනාකරණය කරන්න.".

ගොනු වර්ග (file formats) ගැන විස්තර කිරීමේදී, එම වර්ගයේ නම සාමාන්‍ය අකුරින් දැක්වීම (උදා. JSON, SQLite) හෝ ගොනු දිගුව (file extension) දැක්වීමේදී එයට පෙර තිතක් තබා backticks වලින් ආවරණය කරන්න.(උදා. `.txt`)

If the command that is being described is part of an interactive mode, mention the word "interactive" in a previous example that enters said mode and mark the beginning of the description for the interactive commands with `[Interactive]`.
Interactive mode can be defined as running commands within the command the page describes, and the prompt not having access to programs in $PATH.

### ප්‍රමිතිගත කළ යෙදුම් (Standardized Terms)

ඇතැම් යෙදුම් නැවත නැවතත් පිටු වල යෙදෙන බැවින්, ඒවා එකම ප්‍රමිතියෙන් දැක්විය යුතුය. මේවාට පහත දෑ අයත් වේ:

| යෙදුම              | ප්‍රමිතිය       | විස්තරය                                                                                                                |
|--------------------+----------------+------------------------------------------------------------------------------------------------------------------------|
| Regular expression | `` `regex` ``  | `regex` වචන පෙළක (string) ඇති රටාවන් හඳුනා ගැනීමට භාවිත වේ. (https://en.wikipedia.org/wiki/Regular_expression) |
| Glob pattern       | `` `glob` ``   | `glob` වචන පෙළක (string) ඇති රටාවන් හඳුනා ගැනීමට භාවිත වේ. (https://en.wikipedia.org/wiki/Regular_expression)  |
| Standard input     | `` `stdin` ``  |                                                                                                                        |
| Standard output    | `` `stdout` `` |                                                                                                                        |
| Standard error     | `` `stderr` `` |                                                                                                                        |

## ශීර්ෂය

### යෙදවුම් පිලිබඳ විස්තර (Program description)

- විස්තරය තුල, පිටුවේ මාතෘකාව දැක්වීමෙන් වලකින්න. (e.g. use `A sketching and painting program designed for digital artists` instead of `Krita is a sketching and painting program designed for digital artists`)
- If the program name differs from its executable name, it can be named at the start of the heading (e.g. `rg` and Ripgrep).
- Avoid mentioning that the program is used on the command-line (e.g. use `Ripgrep, a recursive line-oriented search tool` instead of `Ripgrep, a recursive line-oriented CLI search tool`).

For example, when writing documentation for `cd`, a tool to check out and work on a specific directory in the Terminal or Command Prompt, **do not** write a lengthy description such as:

```md
> `cd` is a system tool, available in Windows, macOS, and Linux, to check out a specific directory to get things done in the Command Prompt, Terminal, and PowerShell.
```

It should instead be simplified to make it easier for everyone to read:

```md
> Change the current working directory.
```

### More information links

- On the `More information` link line, provide a direct link to documentation that instructs on how to use the command. We prefer linking to the author's provided documentation but when not available or very lacking in information, use <https://manned.org> as the default fallback for all platforms
(except `osx` and BSD platforms other than FreeBSD).
If there is no documentation page to be found, you can link to the author's website or a third party tutorial.
- Keep the more information link short. Cut out redundant text if possible. For example use https://manned.org/partclone instead of https://manned.org/man/partclone.8 unless there are two different manpages for a command across distributions/platforms i.e. `command.1` and `command.8`.

- For `osx`: Apple distributes the built-in man pages [in Xcode](https://developer.apple.com/documentation/os/reading_unix_manual_pages).
For commands documented there, we recommend using <https://keith.github.io/xcode-man-pages/>, an HTML export of all Apple's man pages bundled with Xcode.

> [!IMPORTANT]
> All links must be enclosed inside angular brackets (`<` and `>`)  for proper rendering in clients.

- It is suggested to use a more information link with English content in both translations and English pages. That's because the links can eventually change, but the translations are often out of sync with the English pages.

#### Versioned links

When a utility or distribution has versioned links for the packages, link to the most recent version of documentation (i.e. `latest`) or none if the website automatically redirects to the latest version of the documentation.

For example, use:

- <https://manpages.debian.org/latest/apt/apt.8.html> instead of <https://manpages.debian.org/bookworm/apt/apt.8.en.html>.
- <https://docs.aws.amazon.com/cdk/latest/guide/cli.html> instead of <https://docs.aws.amazon.com/cdk/v2/guide/cli.html>.

#### Links with locales

When linking pages to websites that have locale settings like the Microsoft Learn links, remove the locale from the address if the website will automatically redirect to the reader's preferred locale setting.
For example, Use <https://learn.microsoft.com/windows-server/administration/windows-commands/cd> instead of
<https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/cd>.

### See also section

- To reference a related command or subcommand, use:

```md
> See also: `command`.
```

- To reference related commands or subcommands, use:

```md
> See also: `command1`, `command2`, `command3`.
```

- When a command features subcommands, those pages can be referenced with the following line. Note that only the subcommand is named:

```md
> Some subcommands such as `commit`, `add`, `branch`, `switch`, `push`, etc. have their own usage documentation.
```

#### Heading order

The heading should adhere to the following order:

```md
> Short description of the functionality.
> Further clarification of the functionality.
> Note: Any note for the usage.
> Some subcommands such as `subcommand1`, `subcommand2` have their own usage documentation.
> See also: `command`.
> More information: <https://example.com>.
```

## උදාහරණ විස්තර

### Short option mnemonics

Short option mnemonics are optional hints that can be added to help users understand the meaning of these short options. The assigned mnemonics should match with the ones in the command's official documentation (e.g. from `man` or `Get-Help`). For example:

```md
- [d]isplay the ins[t]allation [i]D for the current device. Useful for offline license activation:

`slmgr.vbs /dti`

- Display the current license's e[xp]i[r]ation date and time:

`slmgr.vbs /xpr`
```

Note that, in the first example, the `[d]`, `[t]`, and `[i]` characters are enclosed with square brackets to indicate that the `/dti` option of the command is a combination of "display", "installation", and "ID", respectively.
Group consecutive mnemonic characters under the same square brackets, for example: `e[xp]i[r]ation` instead of `e[x][p]i[r]ation`.

**Mnemonic characters must be written in a case-sensitive manner**, even when it is placed as the first character of the sentence (i.e. use `[d]isplay` instead of `[D]isplay`).
This is to avoid conflicts with GNU-style command options which may interpret uppercase options differently than the lowercase ones, such as `-v` for displaying the command's `[v]ersion` number and `-V` to run the command in `[V]erbose` mode.

Option mnemonics may also be used in translations as long as the highlighted word contains similar meanings to the language (commonly English) which the command is written for.
For example, `[d]ownload` in English may be translated into `[d]escargar` in Spanish, `[i]nstall` in English may be translated to `[i]nstallieren` in German, and `[a]pp` in English may be translated into `[a]plikasi` in Indonesian and Malay.

- Optionally, mnemonics and their enclosed terms can be separated with brackets from the rest of the description (i.e. `([a]ll)`) in translations and specific pages to provide additional context or mention a word not present in the description.

> [!NOTE]\
> In cases where the character isn't present in the translated word, you can highlight the option next to the equivalent word or you can add the English word beside the translation inside a bracket.
> For example, `E[x]tract` in English may be translated into `ekstrak [x]` or `ekstrak (E[x]tract)` in Indonesian.

## උදාහරණ විධාන

### Argument order

Try to keep the following order:

- Program name
- Input redirection from a file
- All subcommands
- Positional arguments/Packages/Data/...
- Option flags
- Options with arguments
- Output redirection to a file

For example: `systemctl < input_file.txt status pipewire --user > output_file.txt`

This is only a suggestion and should be disregarded when program functionality or readability dictates otherwise. For example when a page is repeating arguments between commands try to align them vertically.

If the command does multiple things, try to keep the chronological order in which things happen.

### Option syntax

- For user-friendliness, prefer **GNU-style long options** (like `--help` rather than `-h`). Make sure that the options are cross-platform compatible (intended to work the same across multiple platforms) for pages in the `common` directory.
- For letting the client decide whether to show long or short options in commands, use an option placeholder i.e. `{{[-o|--output]}}`.
- If a command only supports short options or the short option greatly differs from the long option, attempt to document what the letter is short for with a [mnemonic](#short-option-mnemonics).
- Prefer grouping flag options together when the program supports it (i.e. `{{[-it|--interactive --tty]}}` instead of `{{[-i|--interactive]}} {{[-t|--tty]}}`).
- Prefer not grouping options that take in arguments (i.e. `{{[-it|--interactive --tty]}} {{[-w|--workdir]}} {{path/to/directory}}` instead of `{{[-itw|--interactive --tty --workdir]}} {{path/to/directory}}`)
- Prefer using a space instead of the equals sign (`=`) to separate options from their arguments (i.e. use `--opt arg` instead of `--opt=arg`), unless the program does not support it.
- Likewise prefer separating shortform options from their arguments with a space (i.e. use `-o arg` instead of `-oarg`), unless the program does not support it.
- If a command only supports `-oarg` and `--opt=arg` the option placeholder should be written like this `{{[-o|--opt=]}}arg`. Keep in mind how the command would look if a client were to display only short or only long options.

### Placeholder syntax

User-provided values should use the `{{placeholder}}` syntax
in order to allow `tldr` clients to highlight them.

> [!TIP]
> It is suggested to enclose placeholders accepting strings as input within quotes. i.e. Use `"{{placeholder}}"` instead of `{{"placeholder"}}`.

Keep the following guidelines in mind when choosing placeholders:

#### Naming

- Use short but descriptive placeholders,
  such as `{{path/to/source_file}}` or `{{path/to/wallet.txt}}`.
- Use [`snake_case`](https://wikipedia.org/wiki/snake_case) for multi-word placeholders unless absolutely necessary for clarity like with `Mb` and `MB`.

#### Paths

- Use `{{filename}}` when just the file name is expected.
- For any reference to paths of files or directories,
  use the format `{{path/to/placeholder}}`,
  except when the location is implicit.
- When the path cannot be relative
  and has to start at the root of the filesystem,
  prefix it with a slash outside the placeholder,
  such as `get /{{path/to/remote_file}}`.
- In case of a possible reference both to a file or a directory,
  use `{{path/to/file_or_directory}}`.

#### Extensions

- If a particular extension is expected for the file, append it.
- If the extension represents the most common format but the command accepts related variations (such as multi-volume `.r00` or `.part1.rar` archives), keep it **inside** the placeholder: `unrar x {{path/to/archive.rar}}`.
- If the command strictly requires one specific extension and no others to function, keep the extension **outside** the placeholder to indicate it is mandatory: `java -jar {{path/to/filename}}.jar`.
- In case a generic extension is needed, use `{{.ext}}`, but **only** if an extension is required.
- For instance, in `find.md`'s example "Find files by extension" (`find {{path/to/root}} -name '{{*.ext}}'`), using `{{*.ext}}` explains the command without being unnecessarily specific.
- In `wc -l {{path/to/file}}`, using `{{path/to/file}}` (without an extension) is sufficient.

#### Grouping placeholders

- If a command can optionally take 1 or more arguments of the same kind, use an ellipsis: `{{placeholder1 placeholder2 ...}}`.
  For instance, if multiple paths are expected, use `{{path/to/directory1 path/to/directory2 ...}}`.
- If the options are mutually exclusive, write it as: `{{placeholder1|placeholder2|placeholder3}}`. If there are more than 3 possible values, you can use `|...` after the last item.
- Use two dots to mark a range of possible values, for example `{{1..5}}` or `{{a..z}}`.

#### Optional placeholders

When documenting optional placeholders like paths or file extensions, it is suggested to specify them in the page or example descriptions instead of the placeholder itself. For example:

- Use `{{path/to/source.ext}}` instead of `{{path/to/source.tar[.gz|.bz2|.xz]}}`.

#### Exceptions

- Do not put placeholders inside placeholders.
- Do not use placeholders when the value is explicitly stated in the description of the command. For example:

```md
- Refresh the output every 2 seconds:

`free {{[-s|--seconds]}} 2`
```

### Keypress syntax

To mark keypresses for TUI or GUI programs, use angle brackets `<` and `>`.

- Single character example: `<a>`.
- Special keys are to be written with [`PascalCase`](https://www.theserverside.com/definition/Pascal-case): `<Ctrl>`, `<Super>`, `<Alt>`, `<Shift>`, `<Cmd>`, `<Option>`, `<Windows>`, `<Enter>`, `<Home>`, `<Space>`, `<Esc>`, `<ArrowUp>`, `<ArrowLeft>`, `<ArrowKeys>`, `<PageUp>`, `<F5>`, `<F12>`, `<LeftClick>`, `<MiddleClick>`, ...
- Special keys can be translated if they have culturally relevant translations.
- When a program takes in uppercase character literals mark them as `<A>` instead of marking it with shift. Otherwise always mark characters in lowercase.
- Mark simultaneous keypresses inside the same angle brackets separated by a single space:  `<Ctrl c>`, `<Alt F4>`, `<Ctrl Shift k>`, `<Super Shift PrtSc>`.
- When writing simultaneous keypresses, keep the following order: `<Ctrl Super Windows Alt AltGr Shift everything_else>`.
- Consecutive keypresses need to be contained in their own angle brackets with no space in between: `<Esc><u>`, `<Ctrl k><Ctrl s>`, `<Enter><~><.>`, `<d><o>`.
- Keys that are typed into a prompt do not need to be marked as keypresses: `<:>help<Enter>`. Note that the context switching keypress is marked in angle brackets despite printing on the prompt.

### Help and version commands

- We generally put, **in this order**, the help and version commands as the **last two** examples of the page to highlight more practical commands at the beginning of the page. They can be replaced to accommodate other useful examples if required.
- For consistency, we prefer generic wording `Display help` and `Display version` for these commands.
- It is suggested to document the help and version examples if the command follows unconventional flags in platforms like Windows.

### Summary

Here's a quick table to summarize the syntax used in `tldr`:

| Syntax | Meaning |
|--------|---------|
| `{{ }}` | Placeholder |
| `path/to/thing` | Filepath |
| `{{[ \| ]}}` | Option placeholder |
| `{{thing1 thing2 ...}}` | One or more arguments |
| `{{thing1\|thing2\|...}}` | Mutually exclusive arguments |
| `...}}` | Continuation of a pattern |
| `{{1..10}}` | Value range |
| `<Ctrl c>` | Keypress |


## Windows-Specific Rules

### General layout

When documenting PowerShell commands, please take note of the following naming conventions.

- The name of the file name must be written in lowercase, such as `invoke-webrequest.md` instead of `Invoke-WebRequest.md`.
- The page title/heading must be written as-is (matching the spelling intended by Microsoft or the PowerShell module author), such as `Invoke-WebRequest` instead of `invoke-webrequest`.
- The command name and options in the examples should also be written as-is, such as `Command-Name {{input}} -CommandParameter {{value}}` instead of `command-name {{input}} -commandparameter {{value}}`.

Due to [various compatibility differences](https://learn.microsoft.com/powershell/scripting/whats-new/differences-from-windows-powershell) and removed Windows-specific commands in PowerShell 6.x, ensure that
the command works on between **PowerShell 5.1** (aka. the "Legacy Windows PowerShell" as installed in Windows 10
and 11), and the **latest version of the Cross-Platform PowerShell** (formerly known as PowerShell Core).

Thus, if the command or its options are unavailable or contain different behaviors between each version, please kindly note them in the descriptions. For example:

```md
# Clear-RecycleBin

> Clear items from the Recycle Bin.
> Note: This command can only be used through PowerShell versions 5.1 and below, or 7.1 and above.
> More information: <https://learn.microsoft.com/powershell/module/microsoft.powershell.management/clear-recyclebin>.
```

### Aliases

Some PowerShell commands may introduce aliases which fall into one of these three categories:

1. **Replaces an existing Windows Command Prompt (`cmd`) command**, such as `cd` aliasing to `Set-Location` with different command options. In this case, add the following alias note into the second line of the original
Command Prompt command's tldr description, for example:

```md
# cd

> Display the current working directory or move to a different directory.
> In PowerShell, this command is an alias of `Set-Location`. This documentation is based on the Command Prompt (`cmd`) version of `cd`.
> More information: <https://learn.microsoft.com/windows-server/administration/windows-commands/cd>.

- View documentation of the equivalent PowerShell command:

`tldr set-location`
```

> [!NOTE]\
> The "View documentation of the equivalent PowerShell command" example is optional and must be excluded if the page already has the maximum number (8) of examples.

2. **Provides a new alias but only executable in PowerShell**, such as `ni` for `New-Item`. In this case, use the [standard alias template](https://github.com/tldr-pages/tldr/blob/main/contributing-guides/translation-templates/alias-pages.md),
but add the word "In PowerShell," (or equivalent) to indicate that the command is exclusive to PowerShell. For example,

```md
# ni

> In PowerShell, this command is an alias of `New-Item`.
> More information: <https://learn.microsoft.com/powershell/module/microsoft.powershell.management/new-item>.

- View documentation for the original command:

`tldr new-item`
```

3. **Provides a new alias that conflicts with other programs**, most notoriously the inclusion of `curl` and `wget` as aliases of `Invoke-WebRequest` (with a non-compatible set of command options).
Note that PowerShell system aliases that fall into this category are commonly exclusive to Windows.

In this case, provide a note and method to determine whether the command currently refers to a PowerShell command (by alias) or others. For example,

```md
# curl

> In PowerShell, this command may be an alias of `Invoke-WebRequest` when the original `curl` program (<https://curl.se>) is not properly installed.
> More information: <https://learn.microsoft.com/powershell/module/microsoft.powershell.utility/invoke-webrequest>.

- Check whether `curl` is properly installed by printing its version number. If this command evaluates into an error, PowerShell may have substituted this command with `Invoke-WebRequest`:

`curl --version`

- View documentation for the original `curl` command:

`tldr curl -p common`

- View documentation for PowerShell's `Invoke-WebRequest` command:

`tldr invoke-webrequest`
```

### Environment variables

For Windows command prompt, prepend and append the environment variable with a percent sign and enclose it with backticks (`%VARIABLE_NAME%`). For example: "Manage the `%JAVA_HOME%` environment variable".

Whereas for Powershell, prepend the environment variable with a dollar sign, Env and a colon, then enclose it with backticks (`$Env:VARIABLE_NAME`). For example: "Manage the `$Env:JAVA_HOME` environment variable".

### More information links

If the link is related to PowerShell command documentation, remove the **documentation version indicator** (in which the version of PowerShell/module that the documentation is derived from), aka.
the part of the address that starts with `?view=`.

- Use <https://learn.microsoft.com/powershell/module/microsoft.powershell.utility/select-string> instead of <https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/select-string?view=powershell-7.4>.
- Use <https://learn.microsoft.com/powershell/module/powershellget/install-module> instead of <https://learn.microsoft.com/en-us/powershell/module/powershellget/install-module?view=powershellget-1.x>.

### Paths

If the command is specific to Windows, write paths with backslashes (`\`) instead of forward slashes (`/`), such as `{{path\to\file_or_directory}}`. Drive letters such as `C:` are optional unless the command input requires an absolute path
or specific drive letter range, such as `cd /d {{C}}:{{path\to\directory}}`.

## භාෂා හා පරිවර්තන නීති

The below section contains additional language and translation-specific rules:

### General

Do not translate `example.com`. The domain is [reserved by IANA for documentation purposes](https://www.iana.org/help/example-domains) and will not be leased to anyone. Translating the website name could put thoughtless users at risk.

> [!IMPORTANT]
> Only translate or update languages you can confidently read and proofread.
> Avoid machine-generated or bulk edits across languages you do not know.
> When you change an English page, it is fine to leave other languages untouched; native speakers and maintainers will sync them later by referring to the [translation dashboards](https://github.com/tldr-pages/tldr-maintenance/issues/127).

### English-Specific Rules

A normal hyphen (`-`) should be used in places where various style guides may recommend en dash (`–`) or em dash (`—`).

- For example, use `for lengths 3-12` rather than `for lengths 3–12`

The reason for this is four-fold:

1. There is no widely accepted standard among various style guides on when each of these dashes should be used.
2. Hyphen (`-`) is the only dash-like character in ASCII, which reduces the likelihood of compatibility issues.
3. Hyphen (`-`) is by far the easiest to type.
4. Many English speakers, especially non-native ones, are not aware of the difference.

### Chinese-Specific Rules

When Chinese words, Latin words, and Arabic numerals are written in the same sentence, more attention must be paid to copywriting.

The following guidelines are applied to Chinese (`zh`) and traditional Chinese (`zh_TW`) pages:

1. Place one space before/after English words and numbers.

- For example, use `列出所有 docker 容器` rather than `列出所有docker容器`.
- For example, use `宽度为 50 个字` rather than `宽度为50个字`.

2. Place one space between numbers and units **except** degrees and percentages.

- For example, use `容量 50 MB` rather than `容量 50MB`.
- For instances of degree and percentage, use `50°C` and `50%` rather than `50 °C` and `50 %`.

3. No additional spaces before/after full-width punctuations.

- For example, use `开启 shell，进入交互模式` rather than `开启 shell ，进入交互模式`

4. Use full-width punctuations except for long Latin clauses.

- For example, use `嗨，你好。` rather than `嗨, 你好.`

5. Use half-width punctuation to end a sentence when the last character is half-width.

- For example, use `将代码转化为 Python 3.` rather than `将代码转化为 Python 3。`

6. Use precise form for technical terms, and do not use unofficial Chinese abbreviations.

- For example, use `Facebook` rather than `facebook`, `fb`, or `脸书`.

To maintain readability and normalization, please comply with the 6 rules above as much as possible when translating pages into Chinese.

For more information and examples of Chinese-specific rules, check out [*Chinese Copywriting Guidelines*](https://github.com/sparanoid/chinese-copywriting-guidelines/blob/master/README.en.md).

### Indonesian-Specific Rules

When translating pages to Indonesian, please keep in mind that we expect `tldr` pages to be easy to read for **both types of Indonesian audiences**, which are:

1. People who prefer to use standard Indonesian technical terms as possible, such as `unduh` for `download`, `awakutu` for `debugging`, and `muat ulang` for `reboot`.

- One of the most comprehensive lists of technical terms can be found under the [BlankOn Linux project](https://dev.blankonlinux.or.id/TimPengembang/Dokumentasi/Panduan/PanduanWiki/KamusBlankOn/).

2. People who prefer to use English words as-is to describe technical terms: `download` for `download`, `debugging` for `debugging`, and `reboot` for `reboot`.

The segmentation of these audiences is noted on [Firefox Public Data Report](https://data.firefox.com/dashboard/usage-behavior):

> For most countries in the top 10, the majority (>90%) of users have their language set to the local language, **with a notable exception in Indonesia, which has about 80% English (US) and 20% Indonesian.**

First, command and example descriptions on pages in Indonesian must be written **without using active verb forms (i.e. those with `ber-` and `me-` prefixes)**. This means that sentences such as:

> **Mengunduh** sebuah file ke dalam suatu direktori
> (i.e. Downloading a file into a directory)

is considered incorrect. The correct form of the sentence should be:

> **Unduh** sebuah file ke dalam suatu direktori

Second, we recommend using the following forms of technical terms to make translated pages easier to read for both types of Indonesian audiences. Some of them may be used as-is, but others must be rewritten using Indonesian standard terms.

| English | Indonesian | Consideration(s) |
|---|---|---|
| App / Application | Aplikasi | The abbreviated word `apl.` is not common to some readers. |
| Boot, Reboot | Muat, Muat ulang | These words are the same for `load` and `reload`. See notes on the bottom section. |
| Client | Klien | |
| Command-line | Command-line | Using the word as-is is preferred over `baris perintah` or `alat berbasis mekanisme baris perintah` (`command-line tool`). |
| Commit (Git) | Commit | |
| Compile, Compiler | Kompilasikan, Pengompilasi | [`kompilasi`](https://kbbi.kemdikbud.go.id/entri/kompilasi) is officially considered as noun. Requires a `-kan` suffix to convert into a verb.  |
| Debugger | Debugger | Preferred over `pengawakutu` (`peng`-[`awakutu`](https://kbbi.kemdikbud.go.id/entri/awakutu)) which is unfamiliar to some readers. |
| Device | Perangkat | Preferred over [`peranti`](https://kbbi.kemdikbud.go.id/entri/peranti). |
| Disc | Disc | Preferred over [`cakram`](https://kbbi.kemdikbud.go.id/entri/cakram) which is unfamiliar by some readers. Use specific words if possible (e.g. CD or DVD).  |
| Execute / Run (a program...) | Jalankan | Preferred over [`eksekusikan`](https://kbbi.kemdikbud.go.id/entri/eksekusikan) which is longer to read and write. |
| File | Berkas | [`berkas`](https://kbbi.kemdikbud.go.id/entri/berkas) is an official term. Additionally, `jalan/menuju/file(_atau_direktori)` is deprecated in favor of `jalan/menuju/berkas(_atau_direktori)`. |
| Generate | Buat | Preferred over [`hasilkan`](https://kbbi.kemdikbud.go.id/entri/hasilkan). Example context: `Buat laporan baru`. |
| Hardware | Perangkat Keras | Preferred over [`peranti`](https://kbbi.kemdikbud.go.id/entri/peranti). |
| Image (as picture or visual image) | Gambar | Do not confuse with `image` as a means of storage. |
| Image (as means of storage, such as CD, ISO, and Docker) | Image | Another recommended word, [`citra`](https://kbbi.kemdikbud.go.id/entri/citra), is not officially recognized for computing. |
| Initialize, Reinitialize | Inisialisasikan, Inisialisasikan Ulang | The word [`inisialisasi`](https://kbbi.kemdikbud.go.id/entri/inisialisasi) is officially considered as noun. Requires a `-kan` suffix to convert into a verb. |
| Interpreter | Interpreter | Preferred over [`penerjemah`](https://kbbi.kemdikbud.go.id/entri/penerjemah) which is also commonly used to describe `translator`. |
| Install, Reinstall | Pasang, Pasang Ulang | Preferred over `instal` [which is not considered a standard word](https://kbbi.kemdikbud.go.id/entri/instal). |
| Load, Reload | Muat, Muat ulang | These words are the same for `boot` and `reboot`. See notes in the bottom section. |
| Options / Preferences (macOS) / Settings | Pengaturan | Preferred over [`opsi`](https://kbbi.kemdikbud.go.id/entri/opsi). |
| Server | Server | Preferred over [`peladen`](https://kbbi.kemdikbud.go.id/entri/peladen) or [`pelayan`](https://kbbi.kemdikbud.go.id/entri/pelayan), which are less common when used in computing contexts. |
| Service | Layanan | The Indonesian standard word is acceptable here. |
| Shell (command-line interface) | Syel | The Indonesian standard word is acceptable here. |
| Software | Perangkat Lunak | Preferred over [`peranti`](https://kbbi.kemdikbud.go.id/entri/peranti). |
| Start, Restart | Mulai, Mulai Ulang / Nyalakan, Nyalakan Ulang | See notes on the bottom section. |
| Update | Perbarui | Do not confuse with `upgrade`. |
| Upgrade | Tingkatkan | Do not confuse with `update`. |

When translating sentences that contain the words `boot` and `load` together, please add the context of the item that is being booted and/or loaded, so the use of the `muat` word may not be ambiguous. For example, when translating:

> Load configuration from a specific file after reboot

Instead of translating the sentence into:

> Muat konfigurasi dari file yang ditentukan setelah muat ulang

Add detailed contexts to remove ambiguity (notice the highlighted word):

> Muat konfigurasi dari file yang ditentukan setelah **pengguna** memuat ulang **sistem operasi**

Similarly, for the word `start` / `mulai`

> Mulai proses server web
> (Start the web server process)

To ensure that the sentence may not be confused with `start processing the web server`, you can use other words such as `nyalakan`:

> Nyalakan proses server web

### French-Specific Rules

- Command and example descriptions on pages in French must use the third person singular present indicative tense (présent de l'indicatif à la troisième personne du singulier).
For example, use `Extrait une archive` rather than `Extraire une archive` or `Extrais une archive`.
- There must be a single blank space between special characters in the descriptions.
For example, use `Plus d'informations : https://example.com.` instead of `Plus d'informations: https://example.com.` and use `Crée une archive à partir de fichiers :` instead of `Crée une archive à partir de fichiers:`.

### Portuguese-Specific Rules

Example descriptions on pages in Portuguese (for both European and Brazilian Portuguese) must start with verbs in the third person singular present indicative tense.
This is because the descriptions must explain what the commands do, making this the correct form to express the intended meaning.

For example, use `Lista os arquivos` instead of `Listar os arquivos`, `Listando os arquivos` or any other form.

### Spanish-Specific Rules

- The descriptions of commands and examples must be conjugated in the third person singular indicative tense. Here are a couple of examples:

```md
> Crea archivos.
```

```md
- Crea un archivo en un directorio:
```

- Preferably, use the word `identificador` instead of `id` in the placeholders of command examples. For example:

```md
{{identificador_de_usuario}}
```

*Writing prepositions is optional*

  However, if the line of a command example exceeds the [maximum length](https://github.com/tldr-pages/tldr/blob/main/.markdownlint.json#L5), choose the word `identificador` or `id` and use it across all placeholders in the page.
