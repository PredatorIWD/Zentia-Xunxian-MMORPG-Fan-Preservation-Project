<div align="center">

**English** | [简体中文 (AI 翻译)](README_zh.md)

# Zentia / Xunxian /《寻仙》MMORPG - Fan Preservation Project

</div>

> [!IMPORTANT]
> **File help request!**  
>
> Any and all Zentia/Xunxian-related files can be incredibly important to the proper preservation of this game, especially any files for the game versions below 3.X.X.X.  
> If you or someone you know played this game long ago (especially in 2008-2012), please search that PC, any old devices, laptops, file backups, and old USB drives for each of these keywords: Zentia, Xunxian, ManualPatch, 寻仙  
> And contact me in case you find **anything** at: luka.celebic12 AT gmail.com 

## Table of Contents

- [Xunxian games summary](#xunxian-games-summary)
- [Purpose](#purpose)
- [My background](#my-background)
- [Current progress](#current-progress)
  - [Archiving](#archiving)
    - [Archiving Xunxian (2008-Today)](#archiving-xunxian-2008-today)
    - [Archiving Zentia (2010-2012)](#archiving-zentia-2010-2012)
    - [Archiving Xunxian published in Malaysia by Cubinet Interactive (Cubizone) (2009-2014?)](#archiving-xunxian-published-in-malaysia-by-cubinet-interactive-cubizone-2009-2014)
    - [Archived versions of other games from the same developer](#archived-versions-of-other-games-from-the-same-developer)
  - [Reverse engineering](#reverse-engineering)
    - [Some of the more important completed tasks](#some-of-the-more-important-completed-tasks)
    - [Reverse engineering game asset packing format: `whpackage1.0` / `whsc1.0` / .dpk](#reverse-engineering-game-asset-packing-format-whpackage10--whsc10--dpk)
      - [Games that use the `whpackage1.0` format](#games-that-use-the-whpackage10-format)
- [Publishing all of the files and the actual reverse-engineering work](#publishing-all-of-the-files-and-the-actual-reverse-engineering-work)
- [Want to help?](#want-to-help)

## Xunxian games summary:

- **《寻仙》(Xunxian)** (Also called《新寻仙》(New Xunxian) [since 18-Dec-2012](https://baike.baidu.com/item/%E6%96%B0%E5%AF%BB%E4%BB%99/1634935))  
PC MMORPG  
Official site: [xx.qq.com](https://xx.qq.com)  
[Released in](https://www.pixelgame.net/pixelsoft/english/xunxian): Mainland China / Hong Kong, China / Taiwan, China / South Korea / Singapore / Malaysia / Thailand / Europe / Vietnam / North America  
Servers online: [27-Oct-2008](https://www.pixelgame.net/pixelsoft/site/xunxian) to today  

- **Zentia** (Europe/USA release of 《寻仙》 with minimal differences, initially codenamed "Project Z")  
PC MMORPG, collaboration with [wikipedia.org/wiki/ChangYou.com](https://en.wikipedia.org/wiki/Changyou.com)  
Official sites: z.us.changyou.com, zentiathegame.com  
Servers online: [Closed Beta Test start 14-Jul-2010](https://web.archive.org/web/20101126235327/http://z.us.changyou.com/news/archive.php) to [shutdown 13-Aug-2012 11:59PM PDT](https://web.archive.org/web/20260302051524/https://mmohuts.com/news/changyou-shutting-down-zentia)  

- **《寻仙手游》(Xunxian Mobile)** ([Some differences](https://www.pixelgame.net/pixelsoft/english/xunxiansy): "simplify the processes to make it more suitable for the growth rhythm of mobile games. At the same time, it would deepen pet-related gameplay and strengthen the interaction between players.")  
[iOS](https://apps.apple.com/cn/app/%E5%AF%BB%E4%BB%99/id1186647303) and Android MMORPG  
Official site: [xxsy.qq.com](https://xxsy.qq.com)  
Servers online: [1-Aug-2017](https://www.pixelgame.net/pixelsoft/english/xunxiansy) to today  

- **《寻仙2》/《寻仙2.0》(Xunxian 2)** (Large remake of the game, upgraded engine, technical but also many visual changes)  
PC MMORPG  
Official site: [xx2.qq.com](https://xx2.qq.com/)  
Servers online: Development-interaction test [31-Aug-2017](https://www.pixelgame.net/pixelsoft/site/history), unrestricted deletion test [30-Mar-2018](https://www.pixelgame.net/pixelsoft/site/history), unrestricted non-deletion test [9-Aug-2018](https://www.sohu.com/a/246247936_650760), to [15-Apr-2024](https://tousu.sina.com.cn/complaint/view/17375328958/) shutdown  

## Purpose:
The end goal of this fan project is preserving everything Xunxian-related for the sake of gaming, artistic, and cultural history, but also for research and educational purposes.  

## My background:
I played and enjoyed Zentia early on when it came out in 2010 for a few hundred hours on a free-to-play account only, and now I want to work to preserve and reverse-engineer that game so that everyone else can one day also have that experience instead of it being lost forever.

I have worked on searching for, researching, and reverse-engineering Zentia/Xunxian-related files on and off, little by little when I had the time, for multiple years, mostly since 2023, but there are still a lot of files left to be found and archived, and even more things to be reverse-engineered.

# Current progress:

# Archiving

I have previously uploaded most of my files to [this Internet Archive page](https://archive.org/details/Xunxian-Zentia-MMORPG-Client-v7-0-26-1). However, constantly updating the page is very tedious since the site can be very fragile when updating 1000+ items, so I won't bother with doing that right now. I will dump all of my files there again at some later point.  
That page already has the most important Zentia files anyway.

This document itself will be the most up-to-date resource that lists which files I've archived.  

Localized game clients of the same game versions but from different regions basically have the exact same content with only a handful of small differences. For example the question and answer UI quiz mini-game, some Chinese culture specific in-game events, anti-addiction system, anti-bot captcha system etc. are ripped out or switched off in the EU/USA release.  
This means that, for example, the EU/USA release of the game (Zentia) which officially ended at 1.4.25.27, can be forcibly patched to a higher version with files from the later Chinese clients, while making sure the new text is translated and any smaller conflicts are resolved, of course.  
It would also, for example, be possible to forcibly patch down the oldest version we have, 1.1.28.2 of EU/USA version (Zentia), with ManualPatch files from v0.X from any other region, and get a partial recreation of the oldest versions of the game. This is one of the reasons why preserving all clients and ManualPatch files from all regions is very important.  

Some of the versions of the game are test realm versions, which get updates first for testing and tweaking before landing in the main game branch. The main and the test game branches intertwine and occasionally touch around the same game version line, i.e., there is only one Chinese game version 2.5.0.1 and it happens to be a test version. So when working with the files, it may be important to be aware if they are for the test version.  

Different regional versions of the game didn't all get updated at the exact same time, so some specific game versions only existed in one region, for example the Chinese game updated from 3.4.33.1 to 3.5.6.1, while the Malaysian one updated from 3.4.34.1 to 3.5.65.1. So there never was, for example, a 3.4.34.1 Chinese version.  

---

### Archiving Xunxian (2008-Today):

**Full clients** (~0.8XXX.XX? to 8.X.X.X+ exist):  
**Have:**  
3.0.4.1 3.0.20.1 3.0.21.1 3.1.0.1 3.1.3.1 3.1.7.1 3.1.22.1 3.2.4.1 3.2.20.1 3.2.22.1 3.3.0.1 3.3.4.1 3.3.21.1 3.4.0.1 3.4.3.1 3.4.23.1 3.5.6.1 3.5.42.1 3.5.63.1 3.6.4.1 3.6.5.1 3.6.42.1 3.7.0.1 3.7.2.1 3.7.40.1 3.8.0.1 3.8.5.1 3.8.10.1 3.8.14.1 3.8.41.1 3.9.0.1 3.9.3.1 3.9.20.1 3.9.22.1 4.1.2.1 4.2.0.1 4.2.2.1 4.3.2.1 7.0.26.1 8.0.3.1 8.1.1.1 8.2.0.1 8.2.3.1  
**Important missing:**  
All before 3.X.X.X to ~0.8XXX.XX? and before?. It's especially important to find any 0.X version of the game.  
...? 0.8011.07, 0.8105.06, XunXian_V0.8204.05.exe, XunXian_V0.8204.07.exe, XunXian_V0.8304.05.exe, 1.1.4.1, XunXian_V1.2.2.1.exe, XunXian_V1.3.45.1.exe, XunXian_V1.4.4.1.exe, XunXian_V1.4.23.1.exe, XunXian_V2.1.4.1.exe ..?  

**ManualPatch files** (File name format: `ManualPatch<fromGameVersion>-<toGameVersion>[-SD].exe`. These contain the **entirety** of all game asset files being updated.):  
**Have:**  
(1720+ in total) From ManualPatch1.0.46.1-1.1.4.1.exe to ManualPatch2.0.24.1-2.0.25.1.exe, from ManualPatch2.0.26.1-2.1.4.1.exe to ManualPatch2.1.24.1-2.1.25.1, and an unbroken line from ManualPatch2.3.23.1-2.3.24.1.exe to the latest game version  
<small>Special patches (mostly fixing some old game issues, ignore): [ManualPatch-XXXDLYC.exe, ManualPatch-XXXDLYC-TYF.exe](https://xx.qq.com/webplat/info/news_version3/154/2233/3889/3892/m2701/201402/246961.shtml), [ManualPatch-3.4.33.1-0514-SD.exe](https://tieba.baidu.com/p/3043028703?pid=50514377099&cid=0#50514377099), [patcherupdate.exe for =<v2.6.2.1](https://xx.qq.com/webplat/info/news_version3/154/26505/26506/26507/m19584/201212/185326.shtml), [ManualPatch_font_noversion.exe, ManualPatch_font_noversion-lt.exe](https://xx.qq.com/web201505/other.shtml)</small>  
**Important missing:**  
(All before ManualPatch1.0.46.1-1.1.4.1.exe) ...? 0.8105.10-0.8105.12 0.8105.12-0.8105.13 0.8105.13-0.8105.14 0.8105.14-0.8105.15 0.8105.15-0.8105.16 0.8105.16-0.8105.17 0.8105.17-0.8105.18 0.8105.18-0.8105.19 0.8105.19-0.8105.20 0.8105.20-0.8204.05 0.8204.05-0.8204.06 0.8204.06-0.8204.07 0.8204.07-0.8204.08 0.8204.08-0.8304.05 0.8304.05-0.8304.06 0.8304.06-0.8304.07 0.8304.07-0.8304.08 0.8304.08-0.8305.05 0.8305.05-0.8305.06 0.8305.06-0.8305.07 0.8305.07-0.8305.08 0.8305.08-0.8305.09 0.8305.09-0.8306.02 0.8306.02-0.8306.03 0.8306.03-0.8306.04 0.8306.04-0.8306.05 0.8306.05-1.0.3.1 1.0.3.1-1.0.4.1 1.0.4.1-1.0.5.1 1.0.5.1-1.0.23.1 1.0.23.1-1.0.24.1 1.0.24.1-1.0.25.1 1.0.25.1-1.0.31.1 1.0.31.1-1.0.32.1 1.0.32.1-1.0.43.1 1.0.43.1-1.0.44.1 1.0.32.1-1.0.44.1 1.0.44.1-1.0.45.1 1.0.45.1-1.0.46.1,  
ManualPatch2.0.25.1-2.0.26.1.exe,  
2.1.25.1-2.1.26.1 2.1.26.1-2.1.27.1 2.1.27.1-2.1.28.1 2.1.28.1-2.1.41.1 2.1.41.1-2.1.42.1 2.1.42.1-2.1.43.1 2.1.43.1-2.1.60.1 2.1.60.1-2.2.3.1 2.2.3.1-2.2.4.1 2.2.4.1-2.2.5.1 2.2.5.1-2.2.21.1 2.2.21.1-2.2.22.1 2.2.22.1-2.2.23.1 2.2.23.1-2.2.25.1 2.2.25.1-2.2.27.1 2.2.27.1-2.2.29.1 2.2.29.1-2.2.42.1 2.2.42.1-2.2.43.1 2.2.43.1-2.2.61.1 2.2.61.1-2.2.63.1 2.2.63.1-2.3.3.1 2.3.3.1-2.3.4.1 2.3.4.1-2.3.5.1 2.3.5.1-2.3.7.1 2.3.7.1-2.3.22.1 2.3.22.1-2.3.23.1,  
Test realm updates: ...? 0.8204.07-0.8304.01 1.0.31.1-1.0.41.1 1.0.41.1-1.0.43.1 1.1.0.1-1.1.1.1 1.1.1.1-1.1.2.1 1.1.6.1-1.1.20.1 1.1.27.1-1.2.0.1 1.2.25.2-1.3.0.1 1.2.25.2-1.3.1.1 1.3.5.1-1.3.20.1 1.3.68.1-1.4.0.1 1.4.46.1-2.0.0.1 2.0.6.1-2.0.8.1 2.1.7.1-2.1.20.1 2.1.24.1-2.1.27.1 2.1.43.1-2.2.0.1 2.2.2.1-2.2.20.1 2.3.2.1-2.3.4.1 2.3.5.1-2.3.6.1 2.3.20.1-2.3.21.1 2.3.24.1-2.4.0.1 ...?  

**Server files:**  
**Have:** "寻仙手工端+寻仙之路+寻仙马端源码" - The widespread, **incomplete**, official Malaysian server-side leak of compiled binaries with symbols. For the game version 3.5.66.1. Basically all of the most important server-side binaries should be there, although some are missing, making this leak not something that can be instantly launched to get a local version of the game running. I have multiple versions of the repack releases of these files, but they all seem to be mostly the same.  
**Important missing:** The actual full Malaysian server leak, and any other server files.  

**Private server clients:**  
**Have:** 10.8复古 (Retro), 95版本客户端, 104服客户端, 105版本客户端, 105下载包1 (XNXM下载包2_version1), 120仙途OL, 仙路有你  
10.8复古 (Retro) is a private server that uses a unique, custom version of the `whpackage1.0` asset encryption, which I have cracked, and according to its decrypted game files it seems to be the Malaysian game version 2.3.25.13.  

---

### Archiving Zentia (2010-2012):

**Full clients** (Game versions 1.1.28.2 to 1.4.25.27 existed, not including the [press release version](https://web.archive.org/web/20101126235327/http://z.us.changyou.com/news/archive.php) which may have been 1.1.28.1):  
**Have:** 1.1.28.2 1.1.28.5 1.1.29.4 1.2.25.4  
**Important missing:** 1.3.X.X, 1.4.X.X, Zentia-1.3.66.10.exe installer  

**ManualPatch files** ([47 existed](https://web.archive.org/web/20120718224402/http://z.us.changyou.com/download/manual.shtml) in total):  
**Have:** (10 + 1 partial) 1.1.28.5-1.1.28.6 1.1.28.6-1.1.28.7(partial, first 3.47MB out of 6.06MB) 1.1.29.19-1.1.29.21 1.3.66.10-1.3.66.11 1.3.66.11-1.3.66.12 1.4.25.16-1.4.25.17 1.4.25.17-1.4.25.18 1.4.25.18-1.4.25.19 1.4.25.19-1.4.25.20 1.4.25.21-1.4.25.22 1.4.25.26-1.4.25.27  
**Important missing:** 1.1.28.2-1.1.28.3 1.1.28.3-1.1.28.4 1.1.28.4-1.1.28.5 1.1.28.6-1.1.28.7 1.1.28.7-1.1.28.10 1.1.28.10-1.1.29.4 1.1.29.4-1.1.29.6 1.1.29.6-1.1.29.7 1.1.29.7-1.1.29.8 1.1.29.8-1.1.29.9 1.1.29.9-1.1.29.11 1.1.29.11-1.1.29.13 1.1.29.13-1.1.29.18 1.1.29.18-1.1.29.19 1.1.29.21-1.1.29.22 1.1.29.22-1.1.29.24 1.1.29.24-1.2.25.4 1.2.25.4-1.2.25.7 1.2.25.7-1.2.25.12 1.2.25.12-1.2.25.13 1.2.25.13-1.2.25.15 1.2.25.15-1.2.25.16 1.2.25.16-1.2.25.18 1.2.25.18-1.2.25.19 1.2.25.19-1.2.25.20 1.2.25.20-1.2.25.23 1.2.25.23-1.2.25.26 1.2.25.26-1.3.66.10 1.3.66.12-1.4.25.12 1.4.25.12-1.4.25.13 1.4.25.13-1.4.25.14 1.4.25.14-1.4.25.15 1.4.25.15-1.4.25.16 1.4.25.20-1.4.25.21 1.4.25.22-1.4.25.23 1.4.25.23-1.4.25.25 1.4.25.25-1.4.25.26  

---

### Archiving Xunxian published in Malaysia by Cubinet Interactive (Cubizone) (2009-2014?):

**Full clients** ([Archived download page](https://web.archive.org/web/20091212154100/http://x2online.cubizone.com/chi/index.php?option=com_content&view=article&id=111&Itemid=132)):  
**Have:** 2.3.25.13("10.8复古 (Retro)" private server  version), 3.5.66.1(version associated with the partial server-side leaked files)  

**ManualPatch files** ([Archived download page](https://web.archive.org/web/20140627025631/http://x2online.cubizone.com/chi/index.php?option=com_content&view=article&id=112&Itemid=133)):  
**Have:** 2.0.8.13-2.1.10.10, 2.1.10.10-2.1.10.11, 2.4.25.11-2.5.29.1, 2.5.29.1-2.6.13.1  

**Known versions missing:** 0.8306.05 1.0.46.1 1.1.28.1 1.1.28.6 1.2.25.1 1.2.25.3 1.3.66.1 1.3.66.2 1.3.66.3 1.3.66.4 1.3.66.5 1.4.48.1 1.4.48.2 1.4.48.3 1.4.48.4 1.4.48.5 2.0.8.10 2.0.8.11 2.0.8.12 2.0.8.13 2.1.10.10 2.1.10.11 2.1.10.12 2.1.10.13 2.1.10.14 2.2.4.10 2.2.4.11 2.2.4.12 2.2.4.13 2.2.4.14 2.2.4.15 2.2.4.16 2.2.4.17 2.2.4.18 2.2.4.19 2.2.4.20 2.2.63.10 2.2.63.11 2.3.25.10 2.3.25.11 2.3.25.12 2.3.25.14 2.3.25.15 2.3.25.16 2.3.25.17 2.4.25.10 2.4.25.11 2.5.29.1 2.6.13.1 2.6.14.1 3.0.29.1 3.0.30.1 3.0.31.1 3.0.32.1 3.0.33.1 3.1.33.1 3.1.34.1 3.2.25.1 3.2.26.1 3.2.27.1 3.2.28.1 3.3.32.1 3.4.33.1 3.4.34.1 3.5.65.1  

---

## Archived versions of other games from the same developer:

Archiving for preservation purposes, but also because most of these games should be using the same custom engine, custom asset formats, and general game architecture, which could help in better understanding Zentia/Xunxian itself.  

<small>I can't spend the huge amount of time scouring the internet for these game versions as I did for Zentia/Xunxian right now. But do contact me if you have more or missing games.</small>

**《寻仙2》/《寻仙2.0》(Xunxian 2)** (Same in-house game engine and its custom asset formats as Xunxian. The game got changed too much for me to care about spending time on it.)  
**Have:** 1.0.1.4? (latest version, still [officially downloadable](https://xx2.qq.com/))

**《寻仙手游》(Xunxian Mobile)** (Very similar game but for mobile, uses Unity instead of the in-house game engine and uses a different, uniquely custom encrypted, custom asset packing format with the custom container: `.pkg` (`PPkg1.0` / `50 50 6B 67 31 2E 30 00`), which I cracked and wrote an unpacker script for.)  
**Have:** 18.5.0 20.2.0 21.2.0 24.1.0 25.1.0 26.2.0 27.3.0 27.3.109

**Blade & Sword 2 (刀剑2)** (Same in-house game engine and its custom asset formats as Xunxian. Initial versions used a slightly different than usual .dpk/whpackage1.0 asset packing container format and unique custom asset encryption, while later versions used a different unique asset container format `.spk` (`spkm1.0` / `73 70 6B 6D 31 2E 30 00`) and unique custom encryption, I cracked the encryption and wrote an unpacker script for the first versions, while the newer versions already had closed-source unpacking tools made for it which I also have.)  
**Have:** 1.0.0.1 (Closed beta test), 4.6.0.001_0? and 45 ManualPatch files ([still available](https://d2.qq.com/down.shtml)), Taiwan server leaked files along with the corresponding client

**《勇者大冒险》手游** (Adventure of the Brave Mobile) (Same in-house game engine and its custom asset formats as Xunxian.)  
**Have:** 1.4.10 1.5.1 1.6.4

**《勇者大冒险》端游** (Adventure of the Brave PC) (Global version published on Steam as "[Global Adventures](https://store.steampowered.com/app/565020/Global_Adventures/)") (Same in-house game engine and its custom asset formats as Xunxian.)  
**Have:** 1.3.41.1 (last Steam version for the global release "Global Adventures")

**《妄想山海》(Wangxiang Shanhai / Fancy World / Chimeraland)** (PC and mobile versions), [shanhai.qq.com](https://shanhai.qq.com/), [Steam](https://store.steampowered.com/app/1913730/Chimeraland/), [22-Jul-2020](https://www.pixelgame.net/pixelsoft/english/wangxiang) to today? (Global version "Chimeraland" shut down on [30-Mar-2024](https://mmos.com/news/chimeraland-shutting-down-on-march-30)), (Uses a different, uniquely custom encrypted, custom asset packing format with the custom container: `.dpk` (`PPkg1.0` / `50 50 6B 67 31 2E 30 00`), which I cracked and wrote an unpacker script for.)  
(For those interested in reverse-engineering Chimeraland I suggest reading [my comment on RaGEZONE](https://forum.ragezone.com/threads/i-joined-for-the-express-purpose-of-archiving-an-mmo-i-once-played.1224804/#post-9451098) as a start.)  
**Have:** PC: 2.3.1.25 (last version published [on Steam](https://store.steampowered.com/app/1913730/Chimeraland/), 15-Dec-2023), Chinese mobile versions: 2.0.5 2.0.6 2.0.7 2.0.9 2.0.10 2.0.11 2.0.12, Global mobile versions: 1.0.5 1.0.7 1.0.8 2.0.2 2.2.1 2.3.1  

# Reverse engineering

A huge amount of work has been done with cumulative months worth of effort put into it, but there is still a lot left to do. Currently login, character creation/loading, entering the game world, movement, some NPC placement and interactions, some combat systems, some UI functionalities and other systems work, but it's still not properly playable and won't be for many months to come.  

### Some of the more important completed tasks:
- Reverse-engineered most of the very complex networking, allowing character management and the most important in-game gameplay systems to work 
- Reverse-engineered the very complex custom game asset `.dpk` archive package `whpackage1.0` format with its multi-stage custom encryptions. Wrote a decryptor/unpacker for it.
- Reverse-engineered most of the custom game asset formats, including the more complex 3D asset formats: `.vmm` (`20 00 00 00 56 4D 4D 00`), `.pmf` (`1C 00 00 00 50 4D 46 00`), `.psf` (`50 53 46 00 C8`), `.paf` (`50 41 46 00 64`/`50 41 46 00 65`), `.short`. Wrote a 3D viewer for them.
- Have access to the, now very easily readable, GUI logic for the entire game
- Set up the game to have arbitrary code execution from within the GUI environment
- Set up the game to utilize only the unpacked game assets (with watching for dynamic changes)
<br>

![](game_asset_viewer.gif)  

## Reverse engineering game asset packing format: `whpackage1.0` / `whsc1.0` / .dpk

Magic bytes `whpackage1.0`: `77 68 70 61 63 6B 61 67 65 31 2E 30`  
Magic bytes `whsc1.0`: `77 68 73 63 31 2E 30`  

Files with the `.dpk` extension that start with the ASCII magic bytes `whpackage1.0` (main header) / `whsc1.0` (chunk header) are a complex, custom, proprietary game asset packing archive file format custom container that uses compression and custom encryptions. It was used since some time before 2008 to the present day by the Chinese game development company "[Pixel Soft](https://www.pixelgame.net)".  

### Games that use the `whpackage1.0` format:

- **《寻仙》(Xunxian)** (Also called《新寻仙》(New Xunxian) [since 18-Dec-2012](https://baike.baidu.com/item/%E6%96%B0%E5%AF%BB%E4%BB%99/1634935))  
PC MMORPG  
Official site: [xx.qq.com](https://xx.qq.com)  
[Released in](https://www.pixelgame.net/pixelsoft/english/xunxian): Mainland China / Hong Kong, China / Taiwan, China / South Korea / Singapore / Malaysia / Thailand / Europe / Vietnam / North America  
Servers online: [27-Oct-2008](https://www.pixelgame.net/pixelsoft/site/xunxian) to today  
**Format status: Cracked the v1 encryption used until before 3.9.70.1 (late 2015/early 2016). Cracked v2 encryption used until before 8.3.0.1 (Oct 2026) (test realm version) (live game still only uses v2). Didn't crack v3 encryption used after.** The v3 version will probably need the Tencent Protect (TenProtect/Anti-Cheat Expert) that is used to pack the game's .exe/.dll files to be reverse-engineered before being cracked, or for someone to dump those .exe/.dll files (outside a VM and using something like TitanHide to not get hit with anti-VM/anti-debug features) after they unpack themselves in RAM and normally start and get in game.  

- **Zentia** (Europe/USA release of 《寻仙》 with minimal differences, initially codenamed "Project Z")  
PC MMORPG, collaboration with [wikipedia.org/wiki/ChangYou.com](https://en.wikipedia.org/wiki/Changyou.com)  
Official sites: z.us.changyou.com, zentiathegame.com  
Servers online: [Closed Beta Test start 14-Jul-2010](https://web.archive.org/web/20101126235327/http://z.us.changyou.com/news/archive.php) to [shutdown 13-Aug-2012 11:59PM PDT](https://web.archive.org/web/20260302051524/https://mmohuts.com/news/changyou-shutting-down-zentia)  
**Format status: Cracked.** (Xunxian v1 encryption)

- **《勇者大冒险》端游** (Adventure of the Brave PC) (Global version published on Steam as "[Global Adventures](https://store.steampowered.com/app/565020/Global_Adventures/)")  
PC MMORPG  
Official site: mx.qq.com, [Steam](https://store.steampowered.com/app/565020/Global_Adventures/)  
Servers online: 2014 to Unknown when it shut down (Global version [29-Dec-2017 to ~16-Feb-2018](https://store.steampowered.com/app/565020/Global_Adventures/))  
**Format status: Cracked.** This game packs assets into the same `whpackage1.0` structured proprietary format, but it uses its own completely different custom encryption that is different than even the one from the mobile version of the game.  

- **《勇者大冒险》手游** (Adventure of the Brave Mobile)  
Mobile MMORPG  
Official site: [mxm.qq.com](https://web.archive.org/web/20200308004836/https://mxm.qq.com/)  
Servers online: [26-Mar-2015](https://www.yoyou.com/shipin/201503/2619719.html) to [10-Oct-2019](https://imotao.com/743.html)  
**Format status: Cracked.** This game packs assets into the same `whpackage1.0` structured proprietary format, but it uses its own completely different custom encryption that is different than even the one from the PC version of the game.  

- **《寻仙2》/《寻仙2.0》(Xunxian 2)** (Large remake of the game, upgraded engine, technical but also many visual changes)  
PC MMORPG  
Official site: [xx2.qq.com](https://xx2.qq.com/)  
Servers online: Development-interaction test [31-Aug-2017](https://www.pixelgame.net/pixelsoft/site/history), unrestricted deletion test [30-Mar-2018](https://www.pixelgame.net/pixelsoft/site/history), unrestricted non-deletion test [9-Aug-2018](https://www.sohu.com/a/246247936_650760), to [15-Apr-2024](https://tousu.sina.com.cn/complaint/view/17375328958/) shutdown  
**Format status: Cracked.** (Same as Adventure of the Brave PC)  

# Publishing all of the files and the actual reverse-engineering work:

I have freely shared my work in some small circles online already and plan to at some point, in the more distant future, publish all of my reverse-engineering work and some special archiving work that was done, all as open source for free one day. However:  
1. The actual, main (Chinese) version of the game is still alive and well, and I don't want to step on any toes of anyone who actually created this good game by publishing files and tools that may aid someone in more easily modding the official game or cheating in it.  
2. Unfortunately, the private server and reverse-engineering scene around this game in China seems to be heavily centered around earning money from the end-users or selling of the files. Given that my work is not complete, releasing any reverse-engineering tools right now would probably mostly just aid those types of people and may help them in earning more money in their closed ecosystems, which I don't want. I want what's best for both the end-users and the company that made the original product.  
3. Publishing any reverse-engineering or special archiving work now could make the official game developers change how those systems work, which could easily make it much harder or impossible from that point onwards to actually preserve certain parts of the game for the sake of video game history.  

In case you are preserving another old but dead game that is utilizing any of the custom and complex game asset packing formats listed here that I have cracked, you can contact me and I may try to unpack/crack those asset files for you. Or, in case you have any other questions or comments, feel free to contact me at: luka.celebic12 AT gmail.com 


# Want to help?

Since I can't know if the many people who are now messaging me about Xunxian are actual true fans of the game that just want to help preserve it or private server owners who want to profit off of my tools, I can't easily share my reverse-engineering work with just anyone.

So for anyone that wants to help as just a genuine fan of the game, they can:

- Help archive the game by locating old (2008-2012) client versions or patches of the game for any version **below** 3.X.X.X.  

    - You can do so by searching all over the internet for it, gaming communities, forums, file hosting websites, reverse-engineering websites, all peer-to-peer networks etc. Especially in China. Especially any old P2P networks in China where these kind of files were shared in 2008-2012. Join, search, and wait in those P2P networks for all Xunxian-related files in case someone one day joins to seed them to you.  
    Post requests for help in locating these files in those communities online and link back to this GitHub page.  

    - Since the game was [released in](https://www.pixelgame.net/pixelsoft/english/xunxian): Mainland China / Hong Kong, China / Taiwan, China / South Korea / Singapore / Malaysia / Thailand / Europe / Vietnam / North America  
    Try to find clients that were specific to some of these other regions, since some of the game clients were translated in other languages and published by separate game publishers on separate websites hosting the game files.  
    For example in Korea, Xunxian had a separate client, was published by "CJ Internet" and was called "심선 온라인" (Simseon Online). You can search and ask around in Korean gaming communities like section.cafe.naver.com/ca-fe, Korean gaming magazine CD preservation groups etc.  

    - You can search for "retro"/"nostalgia" type of Xunxian private servers that are distributing game clients from older versions of the game, that's how I archived the 2.3.25.13 Malaysian version for example. Generally any private server that has an in-game level cap of 95 can potentially be useful, but especially any below 95.  

    - There are also some Chinese (and Korean) old CD preservation groups that digitize and upload old CDs that were distributed in some Chinese magazines and places like that which contained many files on them including game clients since back in those days the internet was much slower and less stable for downloading large game client installers in the browser.  
    Find and properly search through these collections for any discs between 2008-2012, especially 2008/2009.  

    - There are some ManualPatch files that were uploaded to VirusTotal.com that can be downloaded, but an expensive premium/enterprise account is needed to do so, and also to use the Advanced Search site feature to potentially find more files. We would basically need to find someone who has a job as a security malware reverse-engineer with such a premium account in order to get these files.  

    - Aside from the game source code itself leaking or there being an entirely new server-side file leak, it would also be nice to find the **complete** Malaysian server-side files leak.  
    Although from what I understand that is being monopolized by some private server owner in China and won't be shared.  
    The server-side files that are shared/sold online seem to all be incomplete, or at best look like they are complete inside a compressed .zip archive when looking at it with WinRAR/7-zip, but the data inside the archive is actually still incomplete, since when looking at the **raw data** of the .zip archive through a hex editor you see that some of the data inside was zeroed out manually only **after** actually being compressed, leading to the archive viewers to still display correct metadata as if all the files were there, but no longer have the actual data of some files at all.  

- If you have done any reverse-engineering or decompiling of any of these games, you can help by sending your work. Potentially also unpacking/dumping all of the packed game .exe and .dll files of the later game versions, which are packed with Tencent Protect (TenProtect/Anti-Cheat Expert).  

---

<small>*Information mentioned in this project is not exhaustive and might not be fully correct.*</small>  
<small>*This is an unofficial, non-commercial, fan educational research project not affiliated with any of the official companies or official developers.*</small>  
<small>*All game assets and intellectual property belong to their respective owners.*</small>  