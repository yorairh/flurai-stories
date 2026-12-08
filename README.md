# FluRai stories

The picture books of [FluRai](https://github.com/yorairh/flurai)'s Reading → Stories tab. The app carries no story: it reads the story catalog from this repository's [`media` release](https://github.com/yorairh/flurai-stories/releases/tag/media) and downloads each story's pictures and narration from there, so a new story reaches installed apps without an app update.

- `stories/NNNN-slug.json`: one story per file (NNNN is its Global Storybooks number): pages split into words, English, questions and credits.
- `media/NNNN/`: its pictures and narration (01 is the cover and title, 02 onwards the pages).
- `catalog.json`: the catalog as FluRai's content pipeline built it (words resolved to FluRai word ids, furigana, media size and hash).

The tools are in the FluRai repository, which expects this one checked out next to it (`../flurai-stories`): `tools/content/fetch_story.py` fetches a story, `tools/content/build_content.py` checks the stories and writes `catalog.json`, and `tools/content/publish_story.py` publishes them (to a preview catalog for test builds first, then `--live`). Never delete the `media` release: every installed app reads it.

## Credits

The stories, pictures and narration are from [Global Storybooks](https://globalstorybooks.net/) (Japanese: [storybooks-japan](https://global-asp.github.io/storybooks-japan/)), published under Creative Commons licenses (CC BY 3.0 / 4.0, some CC BY-NC). Each story file names its author, illustrator, translator, narrator and license, and the app shows them on the story's last page. The questions and word splits are FluRai's own.
