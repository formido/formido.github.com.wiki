##### Use case for `apply` #####

Quick testing of functions used by jQuery callbacks where `this` is set to the target element.

```javascript 
function highlightSelection() {
  $(this).fadeOut(100).fadeIn(100);
}
highSelection.apply($('#target')[0]);
```
    