# Audiobookshelf with one fix, rebuilt for each release

This branch is the default branch of this fork and holds only the daily job
`.github/workflows/build-patched.yml`. The fix itself is the one commit on the
branch `relink-fix`. The branch `master` is upstream's, untouched; its
workflows never run here, because GitHub runs scheduled jobs from the default
branch only.

Once a day the job checks for a new Audiobookshelf release, puts the fix
commit on top of it, runs upstream's unit tests and publishes
`ghcr.io/<owner>/audiobookshelf:<release>-relink` and `:latest`. If the fix no
longer applies or a test fails, nothing is published.

The fix: when a book's folder moves but every audio and ebook file keeps its
file inode and size, keep the same library item instead of making a new one.
On Unraid's user share a folder's inode can change while its files' do not.

Upstream: https://github.com/advplyr/audiobookshelf. Related upstream issues
and pull requests: #5379, #5380, #5542.
