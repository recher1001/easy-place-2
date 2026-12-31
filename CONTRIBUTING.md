# Contributing

Thanks for helping! You can write in English or German.

## Good places to start

- **Translations:** copy `src/main/resources/assets/easyplace2/lang/en_us.json`, name it after your
  language (for example `fr_fr.json`) and translate the values, not the keys.
- **Skipped blocks:** turn on *Debug messages*, find a block that is skipped although a normal right
  click would place it correctly, and open a bug report with the message.
- **Tests:** add a case to `src/gametest/java/io/github/recher1001/easyplace2/test/EasyPlace2ClientGameTest.java`.

For larger changes, open an issue first so nobody does the work twice.

## Pull requests

1. Fork the repository and create a branch.
2. Keep each pull request to one topic.
3. Run `./gradlew build`. If you changed placement, also run `./gradlew runClientGameTest`.
4. Say what changed and how you tested it.

The mod only does what a player could do with a normal right click. Air place, fake rotations and
special packets are out of scope.

Only submit code you are allowed to share. Contributions are published under the [MIT license](LICENSE).
