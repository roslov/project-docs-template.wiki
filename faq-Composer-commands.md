# Useful commands of Composer

[Composer](https://getcomposer.org/) is a dependency manager for PHP.

Below, I gathered some recommendations about Composer and widely used commands.


## What is Semantic Versioning? How is it helpful in Composer?

[Semantic Versioning](https://semver.org/) describes how package updates should be versioned to keep the stability of your product.

Generally, it has such a format — `MAJOR.MINOR.PATCH`. For example, `2.7.13`.

`MAJOR` version is increased when the package has incompatible changes with the previous version. Back-compatibility is broken. Updating to this version might break your application or make it unstable if you do not update the code of your project.

`MINOR` version is increased when new features are added, or some functional is marked as deprecated but still working. It is back-compatible with the previous minor and patch versions.

`PATCH` version is increased only on bug fixes. It is back-compatible with the previous minor and patch versions.

So updating the package to higher minor or patch versions is safe, and will not affect your project in a bad way.

I would recommend updating minor and patch versions as often as possible. This should bring more stability and fewer security leaks to your project.

If you have a package of version `2.7.13`, you can update without any risk to `2.7.14`, `2.8.0`, `2.8.4`, `2.11.1`, etc. But not to `3.x.x` or higher.

P. S. While most packages support SemVer, not all packages still switched to it, or old packages cannot use it. So pay attention to this first.


## What version constraints are recommended?

While Composer allows using [various types of version constraints](https://getcomposer.org/doc/articles/versions.md#writing-version-constraints) I would not recommend using `*` or exact versions (like `1.2.3`).

A full wildcard version allows you to update the major version that can lead to BC failures.

An exact version will greatly limit the update of dependent components.

My recommendation is to use [the caret version range](https://getcomposer.org/doc/articles/versions.md#caret-version-range-) with only major and minor versions.

For example, `^2.7`.

This will support the semantic versioning described above.

**Recommended template:** `^X.Y`


## Why isn’t it recommended to edit the dependencies in `composer.json`?

If you edit the packages in `composer.json`, it will leave `composer.lock` unchanged. This will lead to the error that both these two files are not up-to-date. And you will need to run the `composer update` command to sync the files and install the components. This may break your app if some components update back-incompatible changes.

For this, use the console commands below.

**Recommended template:** Do not edit `composer.json` manually.


## How to download all dependencies?

During local or server deployment for your project to work, you need to install all Composer packages:

```sh
# Installs production and development dependencies — for development
composer install

# Installs only production dependencies for production use
composer install --no-dev

# Installs components and optimizes autoloader for faster usage. Installation may be slower. Instead of `--optimize-autoloader` you may use `-o`
composer install --optimize-autoloader

# Installs components in non-interactive mode
composer install -n
```

You can combine the options.

**Recommended template for development:** `composer install`

**Recommended template for production:** `composer install -n -o --no-dev`


## How to install a new package?

To install a new package run:

```sh
composer require {some/component}:^X.Y
```

For example, `composer require codeception/codeception:^4.1`

This will install a new package with semantic versioning limits.

In addition to this, I would recommend updating the dependencies for the installed package. This ensures that the package uses the latest stable versions of the dependant components.

To do this just add the `--update-with-dependencies` option:

```sh
composer require {some/component}:^X.Y --update-with-dependencies
```

For example, `composer require codeception/codeception:^4.1 --update-with-dependencies`

You can also install several packages at once:

```sh
composer require {some/component}:^X.Y {another/component}:^A.B --update-with-dependencies
```

Composer will make sure that constraints between all packages are correct.

**Recommended template:** `composer require {some/component}:^X.Y --update-with-dependencies`


## How to update a new package?

To update a package the support SemVer just run:

```sh
composer update {some/component}
```

For example, `composer update codeception/codeception`

If you update a package, it is good to update it with dependencies too:

```sh
composer update {some/component} --with-dependencies
```

As well as above, you can update several components at once:

```sh
composer update {some/component} {another/component} --with-dependencies
```

For example, `composer update codeception/codeception codeception/specify --update-with-dependencies`

If you need to upgrade the major version of a package, or if you need to change its version constraints, use `require` like for the installation:

```sh
composer require {some/component}:^X.Y --update-with-dependencies
```

This will remove the package of an older version, install the newer package, and update the related dependencies.

**Recommended template:** `composer update {some/component} --with-dependencies`


## How to remove a package?

```sh
composer remove {some/component}
```

This will remove a package with its dependencies.

You can also remove several packages at once.

**Recommended template:** `composer remove {some/component}`


## How to validate the Composer files?

Validation is needed to be sure that your JSON and LOCK files are synced (up-to-date) and that your packages are compatible with your system.

This command checks the Composer files:

```sh
composer validate
```

This command may fail with such an error: `The lock file is not up to date with the latest changes in composer.json. You may be getting outdated dependencies. Run update to update them.` It this case you need to [update the LOCK file](#how-to-fix-composerlock).

Or the result may recommend you to update some components or tell you that some packages are not supported by your PHP version, etc. In this case, update or install new packages.


## How to fix `composer.lock`?

After merging two branches or after the manual edit of `composer.json`, the validation command (`composer validate`) may result in the error: `The lock file is not up to date with the latest changes in composer.json. You may be getting outdated dependencies. Run update to update them.`

This means that the packages in `composer.lock` differ from their requirements in `composer.json`. So you need to update `composer.lock`.

After the merge, the only conflict is in the `hash` and `content-hash` lines. But sometimes it may lead to package duplication or other incompatibilities.

To fix this, run:

```sh
composer update --lock
```

This command will not be upgrading the packages. It will only fix the `composer.lock` file.

Do not use the `composer update` command itself as it will upgrade all packages that may lead to a different business result.

**Recommended template:** `composer update --lock`


## When to use `composer update`?

It’s not recommended to use `composer update` itself (without specifying the packages). This may break your app if some components update back-incompatible changes.

The only case when you can use it is when you know that all of your components support SemVer (or have safely set relations), and your business task requires updating all the packages.

This also may be the case when you ofter update packages separately, and you what to update other components not updated by other tasks. Here, only a few packages may be outdated.

So the recommendation here is to update packages separately in scopes of business tasks.

**Recommended template:** Do not use `composer update`


## Other useful commands

`composer outdated` — displays a list of packages that are **outdated**, and may be upgraded.

`composer show -i` — displays a list of **installed** packages and their versions.

`composer prohibits {some/component} ^X.Y` — displays a list of packages which **prevent** you from installing the new packages or upgrading the existing ones.


## What other commands does Composer have?

A list of all commands and options can be found in [the Composer documentation](https://getcomposer.org/doc/03-cli.md).