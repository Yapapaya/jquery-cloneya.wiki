## Default Options

```javascript
	
	$clonecontainer.cloneya({
            minimum		: 1,
            maximum             : 999,
            cloneThis		: '.toclone',
            valueClone		: false,
            dataClone		: false,
            deepClone		: false,
            cloneButton		: '.clone',
            deleteButton	: '.delete',
            clonePosition	: 'after',
            serializeID         : true,
            ignore		: 'label.error',
            defaultCount	: false,
            preserveChildCount  : false
        });
```

### minimum

(*default: 1*)

The minimum number of clones allowed. The event `minimum.cloneya` is triggered when these many clones are left. Only trigerred while deleting.

### maximum

(*default: 999*)

The maximum number of clones allowed. The event `maximum.cloneya` is triggered when these many clones are created. Only triggered while cloning.

Versions < 1.0 was known as *limit*

### cloneThis

(*default: '.toclone'*)

The selector for the element that'll be cloned. Must be a child of the element that CloneYa was instantiated on.
