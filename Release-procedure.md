When a new version is ready, make sure you run the scripts/tag-release.php script to update CHANGELOG.md and generate the new tag, then tag the release:
```
php scripts/tag-release.php
git push origin 2.x-v{x}
mkdir translated
php scripts/translate-docs.php --from 2.x-v1 {fr_FR}
```
