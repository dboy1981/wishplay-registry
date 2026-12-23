# 如意 Wishplay 资源库

[English](README.md)

开源 HTML 游戏的登记库。一个游戏一个 JSON 文件，放在 `games/` 里，只记 GitHub 地址、锁定的版本和自动生成的介绍数据。游戏文件始终留在作者自己的仓库里。

用什么工具做的都可以登记。生成和检查条目的程序在 [Wishplay](https://github.com/dboy1981/Wishplay) 主仓库。

## 登记你的游戏

1. 游戏仓库要公开，根目录放一份 `LICENSE` 和一份 `game.json`。格式见[游戏要满足什么](https://github.com/dboy1981/Wishplay/blob/main/README.zh-CN.md#游戏要满足什么)，`publishers` 里要有你的 GitHub 用户名。
2. 在 GitHub 上发布一个版本。游戏要编译才能玩的，把编译好的文件连同 `game.json`、`LICENSE` 打成一个 zip 附上。不用编译的可以不附，直接用仓库里的文件。
3. 想让别人点开就玩，再开启 GitHub Pages，内容和发布的版本保持一致。不开也能登记，别人要下载到本机玩。
4. Fork 本仓库，然后生成条目：

   ```sh
   git clone https://github.com/你的用户名/wishplay-registry.git
   git clone https://github.com/dboy1981/Wishplay.git
   cd Wishplay
   npm ci --ignore-scripts
   npm start -- entry 你的用户名/游戏仓库 --out ../wishplay-registry
   ```

5. 提交新生成的那个文件，向本仓库的 `main` 提 PR。一个 PR 只登记一个游戏。

收到 PR 后，GitHub 会重新下载并试玩这个游戏，和条目逐项核对。都对得上，提 PR 的人又在 `publishers` 里，就自动合并。第一次提交要等维护者批准，检查才会开始。没通过时，检查记录里会写明哪里不对、正确的内容是什么。

发布新版本以后，重新生成条目，再提一个 PR。

## 推荐别人的游戏

有开源许可证、能直接在浏览器里玩的游戏都可以推荐。先写一个 `draft.json`，`entry` 是游戏的入口页面：

```json
{
  "id": "作者/仓库",
  "status": "indexed",
  "release": { "entry": "index.html" },
  "authored": {
    "title": { "zh": "游戏名" },
    "summary": { "zh": "一句话介绍" },
    "tags": ["益智"],
    "devices": ["phone", "computer"]
  }
}
```

`devices` 写适合在手机（`phone`）还是电脑（`computer`）上玩，要真的试过，没试过就不写。

再运行 `npm start -- entry draft.json --out ../wishplay-registry`，同样提 PR。收不收由维护者决定，条目会标明作者还没有认领。作者可以随时按上面的步骤自己登记，或者提 issue 要求移除。

## 检查哪些内容

- 仓库是公开的，锁定的版本里有 GitHub 认得出的开源许可证。
- 在断网的浏览器里，10 秒内出画面，没有报错和缺失的文件，换个网址目录也能运行。
- 页面没有让玩家复制命令到电脑里运行。骗局就是这样做的，所以正经的安装命令也不行，请写在 README 里。
- 没有夹带密钥。
- 条目里的每一项都和 GitHub 上的内容、试玩的实测结果一致。

会访问外部网站的游戏可以登记，但只能下载到本机玩。

检查通过不代表游戏绝对安全或好玩，也查不出玩到后面才出现的问题。发现侵权或恶意内容，请提 issue。

## 许可证

条目数据采用 [CC0 1.0](LICENSE)，可以随意使用。每个游戏沿用自己的许可证，写在条目的 `repo.license` 里。

## 给维护者

- `check.yml` 只有只读权限，负责重新生成和核对。`merge.yml` 能写入，但不运行游戏，只合并作者自己登记的单个条目，其余的 PR 都留给你处理。
- 检查程序有更新时，把两个文件里的 `ref` 换成 Wishplay 主仓库的新提交号。
- 要下架一个游戏，把条目的 `status` 改成 `blocked`。之后同一个地址不会再自动合并。
