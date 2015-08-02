Classes:
* `text-field`
  * `text-field__input`
    * `text-field__input--textarea`
  * `text-field__label`

Example:
```
<div class="text-field">
    <input type="text" class="text-field__input" placeholder="John Doe" id="name">
    <label for="name" class="text-field__label">Last Name</label>
</div>

<div class="text-field">
    <textarea type="text" class="text-field__input text-field__input--textarea" id="about">I'm awesome!</textarea>
    <label for="about" class="text-field__label">Something about you</label>
</div>
```
Currently Mini Material supports only text fields. Of course you can also use buttons.