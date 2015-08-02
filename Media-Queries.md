Classes:
* `hide--s`
  * `hide--s--down`
* `hide--m`
  * `hide--m--up`
  * `hide--m--down`
* `hide--l--up`
  * `hide--l--up`
  * `hide--l--down`
* `hide--xl`
  * `hide--xl--up`

Example:
```
<div class="hide--s">hide--s</div>

<div class="hide--m--down">hide--m--down</div>

<div class="hide--m--up">hide--m--up</div>

<div class="hide--l--down">hide--l--down</div>

<div class="hide--l">hide--l</div>
```
*hide* classes can be confusing. For example `hide--m--up` doesn't mean *hide above medium* but *hide on medium and above*.
If you watch behaviour of `hide--m--up` and `hide--m--down` while resizing browser window, you will see that `hide--m--down` triggers at the top breakpoint and `hide--m--up` at the bottom one. Thus on the the m-sized screen both of them will be hidden.

There are no *show* classes.