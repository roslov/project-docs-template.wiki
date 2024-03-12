# Issue Templates: Feature and Bug Report #

There are two main issue types — **feature** (improvement, task, etc.) and **bug report**.

## Feature ##

Feature adds new functionality or makes some improvements.

This issue description of this type should contain:

* **goal** to achieve,
* what **problem** will be solved,
* which **solution** should be used *(optional)*,
* how to **test** it on the **development** server,
* how to **test** it on the **production** server *(optional)*,
* **acceptance criteria** under which the task is considered completed.

Example:

> *Title:*

> Add environment variable support

> *Goal:*

> To be able to configure `site using` environment variables instead of configuration files.

> *Problem:*

> `site` uses files `inc/settings.inc.php` and `inc/settings-proj.inc.php` as configuration files. These files contain global PHP constants for different DSNs and settings. However, such an approach as its drawbacks:

> * no default values are configured — therefore, if some constant is missing then the project won’t work even locally;
> * the project won’t work if these files are missing as they are included via include();
> * changing configuration requires manual upload of the updated config files or manual changing of them;
> * using config files does not comply with [the 12-Factor app methodology](https://12factor.net/);
> * using config files is harder to dockerize.

> *Acceptance criteria:*

> 1. `site` must use environment variables for configuration.
> 2. `site` may use config files for local development.

> *Notes:*

> We may use something like [symfony/dotenv](https://packagist.org/packages/symfony/dotenv) or similar.

If the task is complicated and suppose to be done in several steps, it’s better to split it in subtasks.

---

## Bug Report ##

Bug Report should contain at least these blocks:

* **description** of the bug,
* **steps to reproduce** (how to repeat the bug on production server or development server),
* **expected behavior** (what you expected to happen when you followed the instructions),
* **actual behavior** (what happens when you follow the instructions).

Example:

> *Title:*

> Detailed statistics broken

> *Description:*

> Hourly statistics fail to load.

> *Steps to reproduce:*

> 1. Log in as admin on http://example.com/administration/stats
> 2. Click “2014-11-03”
> 3. Click “02:00”

> *Expected behavior:*

> 1. Hourly statistics is shown.

> *Actual behavior:*

> 1. The “Loading” bar appears but nothing is loaded.
> 2. In the console, the error 500 appears on http://example.com/administration/stats/details?dt=201411030200

Bug report may contain additional fields like severity, troubleshooting, workaround, etc.

Screenshots are welcome.

Each bug report should fix **one bug only**. If you found several bugs, they should be placed in different tasks.
