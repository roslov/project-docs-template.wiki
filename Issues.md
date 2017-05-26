# Issue Templates: Feature and Bug Report #

There are two main issue types — **feature** (improvement, task, etc) and **bug report**.

## Feature ##

Feature adds new functionality or makes some improvements.

This issue description of this type should contain:

* **goal** to achieve,
* what **problem** will be solved,
* which **solution** should be used *(optional)*,
* how to **test** it on the **development** server,
* how to **test** it on the **production** server *(optional)*,
* **conditions** under which the task is considered completed.

Example:

> *Title:*

> Before making DNS changes, check if more than one customer will be affected

> *Goal:*

> To prevent accidental changing MX records of customers that are not in the list.

> *Problem:*

> When we make DNS changes to some customers, the other ones having the same MX records will have these records changed too. We have to know about all customers affected by changes.

> *Solution:*

> Before applying changes, the script has to check if there are other customers with MX records that customers from the list have. If such customers are found, the script should display a notification message and not allow make changes until user confirmation.

> *Testing:*

> On the *dev*: if we input customer ids 123, 125 and 140 (http://example.com/script.php?ids=123,125,140) the script should display notification that customers 210 and 218 will be affected. The script should not allow execution until all 123, 125, 140, 210 and 218 will be in the list.

> *Task is considered done:*

> The script finds all affected customers.

If the task is complicated and suppose to be done in several steps, it’s better to split it in subtasks. Subtasks are described similarly.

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

> 1. Hourly statistics will be shown.

> *Actual behavior:*

> 1. The “Loading” bar appears but nothing is loaded.
> 2. In the console the error 500 appears on http://example.com/administration/stats/details?dt=201411030200

Bug report may contain additional fields like severity, troubleshooting, workaround, etc.

Screenshots are welcome.

Each bug report should fix **one bug only**. If you found several bug, they should be placed in different tasks.
