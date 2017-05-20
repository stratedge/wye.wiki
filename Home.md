# Wye

[![Build Status](https://travis-ci.org/stratedge/wye.svg?branch=master)](https://travis-ci.org/stratedge/wye)
[![Latest Stable Version](https://poser.pugx.org/stratedge/wye/v/stable)](https://packagist.org/packages/stratedge/wye)
[![Total Downloads](https://poser.pugx.org/stratedge/wye/downloads)](https://packagist.org/packages/stratedge/wye)
[![License](https://poser.pugx.org/stratedge/wye/license)](https://packagist.org/packages/stratedge/wye)

A library that makes unit testing database-driven code in PHP a breeze. Mock query results and inspect executed statements.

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
            * [Add Single Row](../Defining-Results#add-single-row)
            * [Add Multiple Rows](../Defining-Results#add-multiple-rows)
        * [As Indexed Array with Defined Columns]
            * [Add Single Row](../Defining-Results#add-single-row-1)
            * [Add Multiple Rows](../Defining-Results#add-multiple-rows-1)
    * [Set Last-Insert-ID]
    * [Overrive Row Count]
3. [Todo & Roadmap]

[Introduction]: ../Introduction
[Installation]:../Introduction#installation
[Basic Usage]: ../Introduction#basic-usage
[1. Replace Native PDO]: ../Introduction#1-replace-native-pdo
[2. Define Query Results]: ../Introduction#2-define-query-results
[3. Execute Your Queries]: ../Introduction#3-execute-your-queries
[4. Inspect Executed Queries]: ../Introduction#4-inspect-executed-queries
[5. Reset Wye]: ../Introduction#5-reset-wye

[Defining Results]: ../Defining-Results
[Creating A Result]: ../Defining-Results#creating-a-result
[Attaching A Result]: ../Defining-Results#attaching-a-result
[Adding Rows To Result]: ../Defining-Results#adding-rows-to-result
[As Associative Array]: ../Defining-Results#as-associative-array
[As Indexed Array with Defined Columns]: ../Defining-Results#as-indexed-array-with-defined-columns
[Set Last-Insert-ID]: ../Defining-Results#set-last-insert-id
[Overrive Row Count]: ../Defining-Results#overrive-row-count

[Todo & Roadmap]: ../Todo-&-Roadmap