# Wishplay registry

[简体中文](README.zh-CN.md)

A registry of open-source HTML games. Each game is one JSON file under `games/`, holding its GitHub address, the locked version and generated metadata. The game files stay in the author's own repository.

Browse, search and play the games on the [library's website](https://dboy1981.github.io/wishplay-registry/). It is in Chinese for now.

Games made with any tool are welcome. The program that builds and checks the entries lives in the main [Wishplay](https://github.com/dboy1981/Wishplay) repository. Its messages are in Chinese for now.

## Register your game

1. Make the game repository public, with a `LICENSE` and a `game.json` in the root. See [what a game needs](https://github.com/dboy1981/Wishplay#what-a-game-needs) for the format, and list your GitHub username under `publishers`.
2. Publish a release on GitHub. If the game has to be built, attach a zip with the built files, `game.json` and `LICENSE`. If it runs as is, you can skip the zip and the files in the repository are used.
3. To let people play in one click, turn on GitHub Pages and keep it identical to the release. Without it you can still register, and people download the game to play.
4. Fork this repository, then build the entry:

   ```sh
   git clone https://github.com/your-name/wishplay-registry.git
   git clone https://github.com/dboy1981/Wishplay.git
   cd Wishplay
   npm ci --ignore-scripts
   npm start -- entry your-name/your-game --out ../wishplay-registry
   ```

5. Commit the new file and open a pull request against `main`. One game per pull request.

GitHub then downloads the game again, plays it for a few seconds and compares the result with your entry. If everything matches and you are listed under `publishers`, the pull request is merged automatically. On your first one, a maintainer has to approve the check before it starts. If it fails, the log says what is wrong and what the entry should contain.

The website updates itself after a merge, with a cover taken while the game was being played. It compares every game with its entry once a day and turns off one-click play when the web version no longer matches. So after a new release, a change to the web version or a new repository name, build the entry again and open another pull request.

## Suggest someone else's game

Any game with an open-source license that runs directly in the browser can be suggested. Write a `draft.json`, where `entry` is the page that starts the game:

```json
{
  "id": "owner/repository",
  "status": "indexed",
  "release": { "entry": "index.html" },
  "authored": {
    "title": { "en": "Game title" },
    "summary": { "en": "One sentence about it" },
    "tags": ["puzzle"],
    "devices": ["phone", "computer"]
  }
}
```

`devices` says whether the game suits a phone, a computer or both. Only fill it in if you have tried the game there.

Then run `npm start -- entry draft.json --out ../wishplay-registry` and open a pull request the same way. A maintainer decides whether to accept it, and the entry shows that the author has not claimed it. Authors can register the game themselves at any time, or open an issue to have it removed.

## What is checked

- The repository is public, and the locked version contains an open-source license that GitHub recognizes.
- In an offline browser, the game shows a picture within 10 seconds, has no errors or missing files, and runs from any URL path.
  - GitHub's machines have no graphics card, so a 3D game may take up to 4 minutes there. If it needs more than 10 seconds, that one check is marked as not run. Pull requests from authors cannot pass without it. For games added by someone else, a maintainer confirms it before merging.
- No page tells players to copy a command and run it on their computer. Scam pages work that way, so real install commands are refused too. Keep those in your README.
- No secrets are included.
- Every value in the entry matches GitHub and the measured result.

A game that contacts other sites can be registered, but people have to download it to play.

Passing does not prove that a game is safe or fun, and problems later in the game go unnoticed. Please open an issue about infringing or malicious content.

## License

Entries are released under [CC0 1.0](LICENSE), so you can use them however you like. Each game keeps its own license, listed as `repo.license` in its entry.

## For maintainers

- `check.yml` is read-only and rebuilds the entries. `merge.yml` can write, but never runs a game. It merges only a single entry registered by its author and leaves every other pull request to you.
- `pages.yml` updates the website when entries change, after an automatic merge, and once a day. The step that takes covers runs games, so it is read-only. The step that can publish runs nothing else.
- When the checks change, update `ref` in `check.yml`, `merge.yml`, `pages.yml` and `refresh.yml` to the new commit of the main Wishplay repository. `pages.yml` has it twice.
- GitHub turns `pages.yml` off after 60 days without a commit. Turn it back on from the Actions page.
- If you move the website to your own domain, change `--url` in `pages.yml` too.
- To take a game down, set the entry's `status` to `blocked`. That address will no longer be merged automatically.
