Welcome to the jmagick wiki!


gradle test
- [Build Init Plugin](https://docs.gradle.org/current/userguide/build_init_plugin.html)

```shell


gradle init --type java-library \
            --package magick    \
            --project-name      \
            jmagick --no-split-project --java-version 17
```

ビルドの順序

```
src/main/java以下のJavaソースをclassファイルにコンパイル
次に
src/main/java以下のjavaソースをjniヘッダを生成
その後
src/main/cpp以下のcソースをコンパイル
```