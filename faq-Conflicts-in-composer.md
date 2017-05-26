# How to resolve a conflict in composer.lock?

When you merge a feature branch into `dev` and get a conflict in `composer.lock`, I’ve found these strategies work best for me.

## Just the Hash

If the only conflict is in the `hash` and `content-hash` lines, then pick either choice and then run:

`composer update --lock`

## Any Other Conflict

For any other conflict where you want to keep the current set of versions on `dev`.

Retrieve the correct lock file for `dev`:

` git merge --ours`

Add in each new dependency in the merged `composer.json` that’s not in the original `dev`’s `composer.json`:

`composer require {vendor/package}`

The end result is a `composer.lock` file with the original information from `dev` along with the new packages from the feature branch.

---

*Based on [A few composer tips by Rob Allen ↑](https://akrabat.com/a-few-composer-tips/).*