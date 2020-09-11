# Useful commands of Composer

Composer is a dependency manager for PHP.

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

