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

## Delete Events

### Sequence

 1. delete
 1. before_delete
 1. remove
 1. after_delete

When minimum limit is reached:

 1. delete
 1. minimum
