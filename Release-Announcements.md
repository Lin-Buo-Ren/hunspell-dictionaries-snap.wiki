## Maintainence Links ##
* [ ] [Snapcraft Forums](https://forum.snapcraft.io)
* [ ] [PTT #Linux](http://term.ptt.cc)
* [ ] [Ubuntu Forums](https://ubuntuforums.org)
* [ ] [Ubuntu 正體中文社團](https://www.facebook.com/groups/ubuntu.zh.hant)
* [ ] [Ubuntu 正體中文站](https://www.ubuntu-tw.org)

## English ##
After a day of development and testing, I am thrilled to announce that the unofficial packaging work of the Hunspell Dictionaries Content Snap has finally reached its end.

<https://github.com/Lin-Buo-Ren/hunspell-dictionaries-snap>

The Hunspell Dictionaries Content Snap is an attempt to allow multiple snaps to share a single copy of the Hunspell spellchecking dictionaries for multiple languages via the content interface.  It allows snapped apps. that implements spellchecking via the infamous Hunspell library to not ship independent copies of the spellchecking dictionaries in their snaps, which takes about 200MiB(uncompressed)/32MiB(squashed) of disk space.

This snap does not feature any applications and is not intended to be used by regular users, instead, it is for snap 
packages to implement a counterpart plug to connect and map its content into their snaps.

Refer the following forum topics for its usage:  
[The content interface - doc - snapcraft.io](https://forum.snapcraft.io/t/the-content-interface/1074)

### How to Use ###
The consumer snap's snapcraft.yaml must define a counterpart plug for connection:

```yaml
plugs:
  hunspell-dictionaries-plug:
    content: hunspell-dictionaries
    interface: content
    target: $SNAP/usr/share/hunspell
    default-provider: hunspell-dictionaries:hunspell-dictionaries
```

Then do the regular things, except connecting the plug to `hunspell-dictionaries` snap's `hunspell-dictionaries` slot:

    # Install Snap #
    sudo snap install hunspell-dictionaries
    
    # Connect the Snap to the Mandatory Interface #
    ## hunspell-dictionaries: Providing hunspell dictionaries at $SNAP/usr/share/hunspell ##
    sudo snap connect _consumer_snap_name_:hunspell-dictionaries-plug hunspell-dictionaries:hunspell-dictionaries

### Related Links ###
* Packaging recipe source code  
  <https://github.com/Lin-Buo-Ren/hunspell-dictionaries-snap>
* Desktop: allow access to host hunspell dictionaries - snapd - snapcraft.io  
  <https://forum.snapcraft.io/t/desktop-allow-access-to-host-hunspell-dictionaries/2598>

### Support ###
Please refer our project's issue tracker  
<https://github.com/Lin-Buo-Ren/hunspell-dictionaries-snap/issues>

or create a new topic under `snap` category in the Snapcraft Forums  
<https://forum.snapcraft.io>

### Join Snapcrafters ###
<https://forum.snapcraft.io/t/join-snapcrafters/1325>

## Taiwanese Chinese ##
經過一天的開發與測試，我很高興地宣佈 Hunspell 拼字檢查字典的非官方內容共享Snap軟體包的打包工作已經告一段落。

<https://github.com/Lin-Buo-Ren/hunspell-dictionaries-snap>

[Project]是一個由[Lead Developer]等人所開發的[Project Summary]，[insert introduction here]。

[Motivation of snapping the application]。[Additional information about the snap]。

我們目前正在讓這份成果貢獻至[Project]上游，應在近期內就會有結果，敬請[一同關注]()！

### 如何安裝 ###
```
# 安裝Snap軟體
sudo snap install _snap_name_

# 將Snap軟體連接到選用界面
## removable-media：用於存取位於 `/media/*` 與 `/run/media/*` 中的Git版控庫
sudo snap connect _snap_name_:removable-media
```

### 相關連結 ###
* 打包食譜來源碼  
  <https://github.com/_repo__owner_id__/_repo__id__>
* 上游專案  
  <https://example.com/upstream-project-url>

### 支援 ###
請參閱本專案的議題追蹤系統  
<https://github.com/_repo__owner_id__/_repo__id__/issues>

或是到 Snapcraft 論壇的 snap 主題類別中建檔新主題  
<https://forum.snapcraft.io>

### 成為 Snapcrafters 的一份子 ###
<https://forum.snapcraft.io/t/join-snapcrafters/1325>
