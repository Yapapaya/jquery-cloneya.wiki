CloneYa provides two public methods:

## getOption

Gets the options for a given instance of CloneYa.

```javascript

$cloneContainer.cloneya();

var config = $cloneContainer.cloneya('getOption');

```

## setOption

Sets any option for a given instance of CloneYa.

```javascript

$cloneContainer.cloneya({
    defaultCount: 2
});

var config = $cloneContainer.cloneya('getOption');

console.log(config.defaultCount); // 2

$cloneContainer.cloneya(
    'setOption',
     {defaultCount: 5;}
);

var config = $cloneContainer.cloneya('getOption');

console.log(config.defaultCount); // 5
```

