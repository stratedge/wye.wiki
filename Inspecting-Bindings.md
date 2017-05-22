Whenever you bind a value to a parameter in one of your queries, Wye will store that binding information along with the `PDOStatement` object so that you can inspect the bindings, either for debugging or for writing tests for your assumptions about the flow of data through your application.

# BindingCollection Object

A `BindingCollection` object extends the `Collection` class and operates as an array with additional helper methods. The `BindingCollection` stores `Binding` objects in the order that the values were bound on the statement.

You can retrieve a `BindingCollection` object from a statement by calling `PDOStatement::getBindings()`.

## Has-Parameter

`BindingCollection::hasParameter()` will determine if any of the `Binding` objects in the collection bind a value to the given property.

```php
$statement->bindValue('apparatus', 'Engine 2');

$bindings = $statement->getBindings();

$bindings->hasParameter('apparatus'); //true
```

## Has-Value

`BindingCollection::hasValue()` will determine if any of the `Binding` objects in the collection bind the given value to any property.

```php
$statement->bindValue('apparatus', 'Engine 2');

$bindings = $statement->getBindings();

$bindings->hasValue('Engine 2'); //true
```


## Has-Value-Like

`BindingCollection::hasValue()` will determine if any of the `Binding` objects in the collection bind a value that contains the given value to any property.

```php
$statement->bindValue('apparatus', 'Engine 2');

$bindings = $statement->getBindings();

$bindings->hasValueLike('ine'); //true
```

## Has-Data-Type

`BindingCollection::hasDataType()` will determine if any of the `Binding` objects in the collection bind a value to a property using the given `PDO::PARAM_*` data type.

```php
use PDO;

$statement->bindValue('apparatus', 'Engine 2', PDO::PARAM_STR);

$bindings = $statement->getBindings();

$bindings->hasDataType(PDO::PARAM_STR); //true
```

## Filter-By-Parameter



## Filter-By-Value



## Filter-By-Value-Like



## Filter-By-Data-Type



# Binding Object

A `Binding` object represents a single value being bound to a single parameter with a specific data type. A new object is created with each individual binding.

You can retrieve a `Binding` object from a `BindingCollection`.
