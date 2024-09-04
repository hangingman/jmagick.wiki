Welcome to the jmagick wiki!


gradle test
- [Build Init Plugin](https://docs.gradle.org/current/userguide/build_init_plugin.html)

```shell


gradle init \
  --type java-library \
  --dsl groovy \
  --test-framework junit-jupiter \
  --package my.project \
  --project-name my-project  \
  --no-split-project  \
  --java-version 17


```