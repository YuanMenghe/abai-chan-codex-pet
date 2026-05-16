# 阿白酱 Codex Pet

阿白酱是一个可以放进 Codex 的自定义桌面宠物。这个仓库包含可直接安装的宠物文件、预览图和 zip 安装包。

![阿白酱预览](assets/preview.png)

## 文件结构

```text
pets/
  abai-chan-uploaded/
    pet.json
    spritesheet.webp
assets/
  preview.png
  spritesheet-preview.png
release/
  abai-chan-uploaded.zip
```

## 安装方式

1. 下载 `release/abai-chan-uploaded.zip`。
2. 解压后，把里面的 `abai-chan-uploaded` 文件夹放到你的 Codex 宠物目录。

Windows:

```text
C:\Users\<你的用户名>\.codex\pets\abai-chan-uploaded\
```

macOS / Linux:

```text
~/.codex/pets/abai-chan-uploaded/
```

3. 重启 Codex。
4. 在 Codex 的宠物选择入口里启用阿白酱。

最终目录应当长这样：

```text
.codex/
  pets/
    abai-chan-uploaded/
      pet.json
      spritesheet.webp
```

## 完整 Spritesheet 预览

![阿白酱 spritesheet](assets/spritesheet-preview.png)

## 宠物信息

- ID: `abai-chan-uploaded`
- 显示名: 阿白酱
- 描述: A soft white smiling Codex companion in blue overalls, based on the uploaded pose sheets.
- Spritesheet: `1536x1872`, 8 columns x 9 rows, each cell `192x208`

## 备注

这个仓库主要用于分享和安装阿白酱 Codex Pet。当前没有附加开源许可证；如需二次分发、修改或商用，请先获得作者许可。
