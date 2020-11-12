# Cleaning and transforming data 

As described in the concept the datasets I will be using are the following:

* [Registered_vehicles_fuel](https://opendata.rdw.nl/Voertuigen/Open-Data-RDW-Gekentekende_voertuigen_brandstof/8ys7-d773)
* [Registered_vehicles](https://opendata.rdw.nl/Voertuigen/Open-Data-RDW-Gekentekende_voertuigen/m9d7-ebf2)

Both datasets contain a lot of information about each individual registered car. For my visualization I need to combine the following variables in an array:

* License plate number
* Vehicle type
* Brand
* Trade name
* Fuel used
* CO2 Emission
* Emission code

The outcome would have to look like this:

```js
[
 {
  id: '71SKDF',
  fuel: 'Diesel',
  co2Emission: 171,
  emissionCode: 6
  carInfo: {
    vehicleType: 'Personenauto',
    brand: 'Volkswagen',
    tradeName: 'Polo',  
  }
 }
]
```

To get the desired array of objects I need to do the following things:

1. Fetch data from API.
2. Convert data to JSON.
3. Filter desired columns from both datasets.
4. Convert strings to integers and convert NaN values to null
5. Merge desired columns from datasets in to array of objects using the license plate number from both datasets as a way of matching the data for each individual car.

## 1. Fetch data from API

To fetch the data I wrote the following function:

```js
function getData(url) {
	const response = url.map((url) => fetch(url));
	return Promise.all(response);
}
```

1. Create a function with url as an argument to indicate from which URL the data should be fetched
2. Fetch the data from the url using `fetch()`, store the data into a new array using `url.map()` and finally store the data into a variable.
3. Return a Promise.all once the two URLs have been fetched and stored in variable response. 

## 2. Convert data to JSON

To convert the data to JSON I wrote the following function: 

```js
function convertToJSON(response) {
	const url = response.map((url) => url.json());
	return Promise.all(url).then((result) => result);
}
```

1. Create a function `convertToJSON` with `response` as an argument, response is the data that has been returned in the previous step.
2. Convert the data to JSON using `url.json()` and store the converted data in a new array using `response.map()`
3. Return a promise and once the promise has been fulfilled return the result. 

## 3. Filter desired columns from datasets

To filter the desired columns from both datasets I wrote the following function:

```js
function filterData(dataArray, column) {
	return dataArray.map((result) => result[column]);
}
```

1. Create a function `filterData` taking the array it needs to filter and the desired column as its arguments.
2. Return a new array using `dataArray.map()` and store the entries of the desired column in the array using `(result) => result[column]`.

## 4. Convert strings to integers and convert NaN values to null

The CO2 emission and the emission code are currently string values:

* CO2 Emission: ```'172'```
* Emission code: ```'6'```

These need to be converted to integers. In some entries the CO2 emission and Emission code will be missing. This will result in a NaN when an empty value is converted to an integer. This means that the `NaN` values need to be converted to `null`, to properly signify that this information is missing.

To clean up the data I wrote the following two functions:

```js
function convertToInteger(arr) {
	return arr.map((val) => parseInt(val));
}

function removeNaN(arr) {
	return arr.map((val) => {
		if (isNaN(val)) {
			return null;
		}
		return val;
	});
}
```

`convertToInteger`

1. Create a function convertToInteger taking the array where the values need to be converted as its arguments. 
2. Convert the string values to integers using the `parseInt()` function and create a new array to store the converted values in using `arr.map()`.

`removeNaN`

1. Create a function removeNaN taking the array where the NaN values need to converted as its argument.
2. Use `arr.map` method to store the converted values in a new array. 
3. In the callback function use a `if` statement taking the `isNaN()` function as its condition to recognize if a value is NaN. When condition is met `return null`
4. Return the converted values 

## 5. Merge filtered columns into one array of objects (in progress)

Before merging the data all together I want to first merge the filtered columns that belong to each dataset. This would create the two following array of objects once both combined:

```js
[
 {
  id: '71SKDF',
  fuel: 'Diesel',
  co2Emission: 171,
  emissionCode: 6
 }
]

[
 {
  id: '71SKDF',
  vehicleType: 'Personenauto',
  brand: 'Volkswagen',
  tradeName: 'Polo',
 }
]
```

To merge arrays I wrote the following function:

```js
function mergeArray(mainArray, array1, array2, array3) {
	return mainArray.map((val, idx) => ({
		id: val,
		vehicleType: array1[idx],
		brand: array2[idx],
		tradeName: array3[idx],
	}));
}
```

1. Create a function named `mergeArray` taking the arrays that need to be merged as the arguments. 
2. Store the merged array in a new array using the `map()` method with a callback function that takes the value and index number of an entry as its argument. 
3. Create properties for the values and store the values according to the property type. 

This results in:

```js
[
 {
  id: '71SKDF',
  fuel: 'Diesel',
  co2Emission: 171,
  emissionCode: 6
 }
]
```

When the second set of arrays is merged it is time to merge these two arrays into an array of objects that contains information of each registered car in the Netherlands. To do this I wrote the following function:

```js
function mergeDatasets(a, b) {
	const carInfo = a;
	const fuelInfo = b;

	const result = carInfo.map((carInfo, i) => {
		const fuelInfo = fuelInfo.find((carInfo) => carInfo.id === fuelInfo.id);
		carInfo.fuelInfo = fuelInfo;
		console.log(i);
		return carInfo;
	});
	const matchedData = result.filter((x) => x.carInfo);
	return matchedData;
}
```

1. Create a function named `mergeDatasets` taking `a` and `b` as its arguments. 
2. Assign variables to the passed arrays in the arguments
3. Create variable `result` to store the value of the merged array. 
4. Create a new array for the merged array using the `map()` method with a callback function that uses the `find()` method to find matches between the `id` to nest the correct fuelInfo array into the designated carInfo array.
5. Assign the value of fuelInfo to carInfo.fuelInfo
6. Return carInfo
7. Store the results of the matched data into `matchedData` variable using the `filter()` method. 

This will result in the following:

```js
[
 {
  id: '71SKDF',
  vehicleType: 'Personenauto',
  brand: 'Volkswagen',
  tradeName: 'Polo'
  fuelInfo: {
    id: '71SKDF',
    fuel: 'Benzine',
    co2Emission: 171,  
    emissionCode: 4
  }
 }
]
```






