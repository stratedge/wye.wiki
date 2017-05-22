# Wye

[![Build Status](https://travis-ci.org/stratedge/wye.svg?branch=master)](https://travis-ci.org/stratedge/wye)
[![Latest Stable Version](https://poser.pugx.org/stratedge/wye/v/stable)](https://packagist.org/packages/stratedge/wye)
[![Total Downloads](https://poser.pugx.org/stratedge/wye/downloads)](https://packagist.org/packages/stratedge/wye)
[![License](https://poser.pugx.org/stratedge/wye/license)](https://packagist.org/packages/stratedge/wye)

A library that makes unit testing database-driven code in PHP a breeze. Mock the native PDO class, define query results, and inspect executed statements.

"[In firefighting a] hose appliance used for splitting one line into two discharges. Often a gated wye is used to allow and disallow water flow through the two separate discharges." - [https://en.wikipedia.org/wiki/Glossary\_of\_firefighting\_equipment#Wye](https://en.wikipedia.org/wiki/Glossary\_of\_firefighting\_equipment#Wye)

## Contents

1. [Introduction]
    * [Installation]
    * [Basic Usage]
        * [1. Replace Native PDO]
        * [2. Define Query Results]
        * [3. Execute Your Queries]
        * [4. Inspect Executed Queries]
        * [5. Reset Wye]
2. [Defining Results]
    * [Creating A Result]
    * [Attaching A Result]
    * [Adding Rows To Result]
        * [As Associative Array]
            * [Add Single Row](Defining-Results#add-single-row)
            * [Add Multiple Rows](Defining-Results#add-multiple-rows)
        * [As Indexed Array with Defined Columns]
            * [Add Single Row](Defining-Results#add-single-row-1)
            * [Add Multiple Rows](Defining-Results#add-multiple-rows-1)
    * [Set Last-Insert-ID]
    * [Overrive Row Count]
3. [Inspecting Execution Info]
    * [Get Number Of Queries Executed]
    * [Get All Executed Queries]
    * [Get Single Executed Query]
    * [Inspect An Executed Query]
        * [Get The SQL Statement]
        * [Get Parameter Bindings]
4. [Inspecting Bindings]
    * [BindingCollection Object]
        * [Array Behavior]
        * [Has-Parameter]
        * [Has-Value]
        * [Has-Value-Like]
        * [Has-Data-Type]
        * [Filter-By-Parameter]
        * [Filter-By-Value]
        * [Filter-By-Value-Like]
        * [Filter-By-Data-Type]
    * [Binding Object]
        * [Get-Parameter]
        * [Get-Value]
        * [Get-Data-Type]
        * [Is-Data-Type]

3. [Todo & Roadmap]

[Introduction]: https://github.com/stratedge/wye/wiki/Introduction
[Installation]: https://github.com/stratedge/wye/wiki/Introduction#installation
[Basic Usage]: https://github.com/stratedge/wye/wiki/Introduction#basic-usage
[1. Replace Native PDO]: https://github.com/stratedge/wye/wiki/Introduction#1-replace-native-pdo
[2. Define Query Results]: https://github.com/stratedge/wye/wiki/Introduction#2-define-query-results
[3. Execute Your Queries]: https://github.com/stratedge/wye/wiki/Introduction#3-execute-your-queries
[4. Inspect Executed Queries]: https://github.com/stratedge/wye/wiki/Introduction#4-inspect-executed-queries
[5. Reset Wye]: https://github.com/stratedge/wye/wiki/Introduction#5-reset-wye

[Defining Results]: https://github.com/stratedge/wye/wiki/Defining-Results
[Creating A Result]: https://github.com/stratedge/wye/wiki/Defining-Results#creating-a-result
[Attaching A Result]: https://github.com/stratedge/wye/wiki/Defining-Results#attaching-a-result
[Adding Rows To Result]: https://github.com/stratedge/wye/wiki/Defining-Results#adding-rows-to-result
[As Associative Array]: https://github.com/stratedge/wye/wiki/Defining-Results#as-associative-array
[As Indexed Array with Defined Columns]: https://github.com/stratedge/wye/wiki/Defining-Results#as-indexed-array-with-defined-columns
[Set Last-Insert-ID]: https://github.com/stratedge/wye/wiki/Defining-Results#set-last-insert-id
[Overrive Row Count]: https://github.com/stratedge/wye/wiki/Defining-Results#overrive-row-count

[Inspecting Execution Info]: https://github.com/stratedge/wye/wiki/Inspecting-Execution-Info
[Get Number Of Queries Executed]: https://github.com/stratedge/wye/wiki/Inspecting-Execution-Info#get-number-of-queries-executed
[Get All Executed Queries]: https://github.com/stratedge/wye/wiki/Inspecting-Execution-Info#get-all-executed-queries
[Get Single Executed Query]: https://github.com/stratedge/wye/wiki/Inspecting-Execution-Info#get-single-executed-query
[Inspect An Executed Query]: https://github.com/stratedge/wye/wiki/Inspecting-Execution-Info#inspect-an-executed-query
[Get The SQL Statement]: https://github.com/stratedge/wye/wiki/Inspecting-Execution-Info#get-the-sql-statement
[Get Parameter Bindings]: https://github.com/stratedge/wye/wiki/Inspecting-Execution-Info#get-parameter-bindings

[Inspecting Bindings]: https://github.com/stratedge/wye/wiki/Inspecting-Bindings
[BindingCollection Object]: https://github.com/stratedge/wye/wiki/Inspecting-Bindings#bindingcollection-object
[Array Behavior]: https://github.com/stratedge/wye/wiki/Inspecting-Bindings#array-behavior
[Has-Parameter]: https://github.com/stratedge/wye/wiki/Inspecting-Bindings#has-parameter
[Has-Value]: https://github.com/stratedge/wye/wiki/Inspecting-Bindings#has-value
[Has-Value-Like]: https://github.com/stratedge/wye/wiki/Inspecting-Bindings#has-value-like
[Has-Data-Type]: https://github.com/stratedge/wye/wiki/Inspecting-Bindings#has-data-type
[Filter-By-Parameter]: https://github.com/stratedge/wye/wiki/Inspecting-Bindings#filter-by-parameter
[Filter-By-Value]: https://github.com/stratedge/wye/wiki/Inspecting-Bindings#filter-by-value
[Filter-By-Value-Like]: https://github.com/stratedge/wye/wiki/Inspecting-Bindings#filter-by-value-like
[Filter-By-Data-Type]: https://github.com/stratedge/wye/wiki/Inspecting-Bindings#filter-by-data-type
[Binding Object]: https://github.com/stratedge/wye/wiki/Inspecting-Bindings#binding-object
[Get-Parameter]: https://github.com/stratedge/wye/wiki/Inspecting-Bindings#get-parameter
[Get-Value]: https://github.com/stratedge/wye/wiki/Inspecting-Bindings#get-value
[Get-Data-Type]: https://github.com/stratedge/wye/wiki/Inspecting-Bindings#get-data-type
[Is-Data-Type]: https://github.com/stratedge/wye/wiki/Inspecting-Bindings#is-data-type

[Todo & Roadmap]: https://github.com/stratedge/wye/wiki/Todo-&-Roadmap
