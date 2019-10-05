## Introduction
The ranking service is a powerful set of features to help you move nodes around in your form. It preserves the order in which you want your inputs or html elements to appear in your forms.

## List of available methods
[add]() - [after]() - [ahead]() - [before]() - [down]() - [inRanking]() - [last]() - [move]() - [rank]() - [remove]() - [reverse]() - [shuffle]() - [sortByRank]() - [toggle]() - [toIndex]() - [toRank]() - [up]()

## add
Add an node in the rankings.  
Return the rank of the new node.

```php
$form->ranking->add($input);
```

## after
Move the node after another node in the ranking.

```php
$form->ranking->move($node)->after($afterNode);
```

## ahead
Move the node first in the ranking.

```php
$form->ranking->move($node)->ahead();
```

## before
Move the node before another node in the ranking.

```php
$form->ranking->move($node)->before($beforeNode);
```

## down
Move the node one rank down.  
Return the new rank of the downgraded node.

```php
$form->ranking->move($node)->down();
```

## inRanking
Check that the node is in the ranking.

```php
$form->ranking->inRanking($node);
```

## last
Move the node last in the ranking.  
Return the rank of the last node.

```php
$form->ranking->move($node)->last();
```