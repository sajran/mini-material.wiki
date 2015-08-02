Classes:
* `page__header`
  * `page__header--large`
  * `page__header--compact`
  * `page__header__title`
    * `page__header__title__link`
  * `nav`
    * `nav__list`
      * `nav__list__item`
        * `nav__list__item__link`
        * `nav__list__item__link--active`

Example:
```
<header class="page__header page__header--large">
    <h1 class="page__header__title">
        <a href="#" class="page__header__title__link">Page Title</a>
    </h1>
    
    <nav class="nav">
        <ul class="nav__list">
            <li class="nav__list__item"><a class="nav__list__item__link nav__list__item__link--active" href="#">Link 1</a></li>
            <li class="nav__list__item"><a class="nav__list__item__link" href="#">Link 2</a></li>
            <li class="nav__list__item"><a class="nav__list__item__link" href="#">Link 3</a></li>
        </ul>
    </nav>
</header>
```
*large* and *compact* header structure is the same.