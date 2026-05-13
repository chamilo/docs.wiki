When a new version is ready, make sure you run the scripts/tag-release.php script to update CHANGELOG.md and generate the new tag, then tag the release:
```
php scripts/tag-release.php
git push origin 2.x-v{x}
```

Translate to other languages:
```
mkdir translated
php scripts/translate-docs.php --from 2.x-v1 {fr_FR}
# create the language-specific branch if necessary with git checkout -b 2.x-{lang}
git checkout 2.x-fr && rsync -av translated/fr_FR/ ./ && git add -A -- ':!translated/'
git checkout 2.x
```

If any single file failed, use the --single-file option:
```
php scripts/translate-docs.php --force --single-file teacher-guide/assessing-learners/exercises.md fr_FR
```
