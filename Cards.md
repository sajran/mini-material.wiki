Classes:
* `card`
  * `card__image`
    * `card__image__img`
  * `card__title`
  * `card__content`
  * `card__actions`
    * `card__actions__button`

Example:
```
<article class="card">
    <div class="card__image">
        <img src="images/image.jpg" alt="Pretty image" class="card__image__img">
    </div>

    <h3 class="card__title">Card</h3>

    <div class="card__content">
        <p>Content</p>
    </div>

    <div class="card__actions">
        <a href="#" class="card__actions__button">Action 1</a>
        <a href="#" class="card__actions__button">Action 2</a>
    </div>
</article>
```
`card__image` and `card__actions` are optional.