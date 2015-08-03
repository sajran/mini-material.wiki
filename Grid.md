Classes:
* `grid`
  * `grid__col`
    * `grid__col--1`
    * `grid__col--`*`fraction`*

Example:
```
<div class="grid">
    <div class="grid__col grid__col--1 grid__col--m--1-2 grid__col--l--1-3">
    </div>

    <div class="grid__col grid__col--1 grid__col--m--1-2 grid__col--l--1-3">
    </div>

    <div class="grid__col grid__col--1 grid__col--l--1-3">
    </div>
</div>
```
Width of the column is expressed as fraction separated by dash. There is no *2-2* or *3-3* classes, use 1 instead.