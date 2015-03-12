## Namespace

All CloneYa events have a namespace of *cloneya*. So, each event can be accessed as `eventname.cloneya` 

## Clone Events

### Sequence

 1. clone
 1. before_clone
 1. form_input
 1. after_clone
 1. before_append
 1. after_append

When maximum limit is reached:

 1. clone
 1. maximum

### clone

(*params: toClone*)

The main clone event. This is triggered by the click event of the `cloneButton`. Passes the item to be cloned. CloneYa itself binds to this event to try and clone `toClone`.

```javascript
$clonecontainer.on('clone.cloneya', function (event, toClone) {
    // do something
}
```
If not using `cloneButton`, you could trigger the cloning from an external control like this:

```javascript
// $toclone is what we want to clone
$customcloneButton.on('click',function(){
    $clonecontainer.triggerHandler('clone.cloneya',[$toclone]);
});
```

Was called *clone_clone* in versions < 1.0.

### before_clone

(*params: toClone*)

Triggered just before the jQuery `clone()` function is run. Passes the item to be cloned.

Was called *clone_before_clone* in versions < 1.0.

### form_input

(*params: input, toClone, newClone*)

Triggered for each form input in the newly created clone. Passes the input itself, the item to be cloned and the newly created clone. Useful for manipulating indexes of form inputs. 

```javascript
$clonecontainer.on('form_input.cloneya', function (event, input, toClone, newClone) {
    // manipulate input's name attribute to manipulate index
}
```

Was called *clone_form_input* in versions < 1.0.

### after_clone

(*params: toClone, newClone*)

Triggered after the jQuery `clone()` function is run and `form_input` is done. Passes the item to be cloned and the new clone created.

Was called *clone_after_clone* in versions < 1.0.

### before_append

(*params: toClone, newClone*)

Triggered just before the new clone is appended to the DOM. Passes the item to be cloned and the new clone created.

Was called *clone_before_append* in versions < 1.0.

### after_append

(*params: toClone, newClone*)

Triggered just after the new clone is appended to the DOM. Passes the item to be cloned and the new clone created.

Was called *clone_after_append* in versions < 1.0.

## Delete Events

### Sequence

 1. delete
 1. before_delete
 1. remove
 1. after_delete

When minimum limit is reached:

 1. delete
 1. minimum
