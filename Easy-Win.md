props to [@rahatarmanahmed](https://github.com/rahatarmanahmed)
```js
var winTheGame = function() {
	increaseUnits();
	$('button[ng-disabled="_units < item.cost"]').click();
}

i = setInterval(winTheGame, 0);
```